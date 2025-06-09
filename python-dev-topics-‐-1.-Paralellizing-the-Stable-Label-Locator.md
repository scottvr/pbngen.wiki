[PbNgen](https://github.com/scottvr/pbngen)'s "stable label" placement algorithm is based on this javascript
snippet from Daniel Munro's PBNify:

``` javascript
var sameCount = function(mat, x, y, incX, incY) {
    var value = mat[y][x];
    var count = -1;
    while (x >= 0 && x < mat[0].length && y >= 0 && y < mat.length && mat[y][x] == value) {
	count++;
	x += incX;
	y += incY;
    }
    return count;
};

var getLabelLoc = function(mat, region) {
    var bestI = 0;
    var best = 0;
    for (var i = 0; i < region.x.length; i++) {
	var goodness = sameCount(mat, region.x[i], region.y[i], -1, 0) * 
	    sameCount(mat, region.x[i], region.y[i], 1, 0) *
	    sameCount(mat, region.x[i], region.y[i], 0, -1) *
	    sameCount(mat, region.x[i], region.y[i], 0, 1);
	if (goodness > best) {
	    best = goodness;
	    bestI = i;
	}
    }
    return {
	value: region.value,
	x: region.x[bestI],
	y: region.y[bestI]
    };
};
```

This algorithm iterates through pixels and then, for each pixel, counts contiguous neighbors in four directions. Essentially it finds a spot that is:
- not near an edge
- not overlapping a boundary
- "centered" the way humans see and think

This is decidedly better than my initial `centroid` logic. Since I already had two label placement strategies with succinct identifiers, this method needed a more unique name than just `getLabelLoc` and I arrived at calling it `stable`, which pleasantly rhymes with `label`, to go with my existing `centroid` and `diagonal`  methods. But, it is written in javascript so my second order of business was to convert that logic to Python:

``` python
def find_stable_label_pixel(region_mask):
    """
    Find the most 'stable' label location within a binary region.
    A stable location is one that is most deeply surrounded by the same value
    in all four cardinal directions. Hat tip to Dan Munro for his pbnify JS that inspired this.

    Args:
        region_mask (np.ndarray): Binary 2D array where 1=region, 0=outside

    Returns:
        (int, int): (x, y) coordinate of the most stable pixel
    """
    h, w = region_mask.shape
    best_score = -1
    best_coord = (0, 0)

    def same_count(x, y, dx, dy):
        count = -1
        while 0 <= x < w and 0 <= y < h and region_mask[y, x] == 1:
            count += 1
            x += dx
            y += dy
        return count

    # Get all region pixel coords
    ys, xs = np.nonzero(region_mask)
    for x, y in zip(xs, ys):
        score = (
            same_count(x, y, -1, 0) *  # left
            same_count(x, y, 1, 0) *   # right
            same_count(x, y, 0, -1) *  # up
            same_count(x, y, 0, 1)     # down
        )
        if score > best_score:
            best_score = score
            best_coord = (x, y)

    return best_coord
```

You can see that while it is already operating on pixels stored in a NumPy ndarray, this is far from optimal and just brutishly iterates over every nonzero pixel. This was still the most graceful, but also by far the slowest of my three algorithms used, and since I wanted to carpet the colored regions with repeating palette index digits and not just place one single well placed digit in a region, I relegated this new routine for when my app needed to find the best place to put tricky labels in small regions that wouldn't conveniently fit a ["quincunx"](https://en.wikipedia.org/wiki/Quincunx) of `tile-spacing` dimensions. But even this, when iterating over millions of pixels in hundreds of regions caused me to be unable to use this elegant method. If only there was a way to hardware-accelerate the calculations! 

GPUs are tremendously good at carrying out parallel calculations, which is what made them initially so good for, well, *graphics*... but aside from making *use* of CUDA-accelerated code such as PyTorch, I don't have the maths background to do much more than say "matrix" and "vector" at the right time to sound smarter so I though that writing this for CUDA properly, quickly, would be beyond me. Enter the LLM.

I asked Google Gemini Alpha 2.5 Pro if it knew how I could improve the performance of these many small, repetitive calculations by GPU-optimizing the code. Gemini did not disappoint me, in fact with this one function I was able to realize a 50x performance boost (yes 50x - 5000%, not 50%!) in a feature I am developing for PbNgen (called `blobify`) by optimizing this single function, as it was iterating over millions of pixels in hundreds of regions.

The core idea was to replace the per-pixel iteration and directional counting with vectorized operations - specifically, replacing the pixel-by-pixel loop with optimized array operations using NumPy (which is very good at working with arrays), and more specifically, using the hardware-accelerated version of NumPy called CuPy. The strategy involves calculating run lengths for all pixels simultaneously using a single vectorized approach, replacing the nested loops of the original logic. 

I wanted the application to still work in a CPU-only environment, but didn't know how I would manage this loading and offloading of data to and from the GPU and not have tons of if/else cases for GPU/CPU code. Gemini gave me this pattern:

``` python
try:
    import cupy as xp
    import cupyx.scipy.ndimage as ndi_xp
    # Optional: Check for actual GPU availability
    if not xp.cuda.is_available():
        raise ImportError("CuPy found but CUDA not available")
    GPU_ENABLED = True
    print("segment.py: Using CuPy for GPU acceleration.")
except ImportError:
    import numpy as xp
    import scipy.ndimage as ndi_xp
    GPU_ENABLED = False
    print("segment.py: CuPy not available or not usable, falling back to NumPy/SciPy.")
```

This imports CuPy if CUDA is available, and falls back to importing NumPy if not, attaching either to the namespace `xp` (traditionally NumPy is imported as `np`) allowing me to avoid all of the if/else's I initially worried about. With this done, we can access whichever is available of NumPy or CuPy's shape() and nonzero(), etc methods with a single syntax of xp.shape() and xp.nonzero, etc.

With that done, we're ready to start optimizing find_stable_label_pixel() and create a helper function similar to sameCount()/same_count():

1. Directional Run-Length Calculation:

- _scan_runs_rowwise_left_to_right(matrix_rows). This function takes a 2D array where each row represents a line of pixels.
- for every 1 in each row, the length of the continuous run of 1s starting at that pixel and extending to the right (inclusive of the starting pixel).
- This is achieved efficiently by scanning each row from right to left. If a pixel matrix_rows[r, c] is 1, its run length is 1 + the run length of the pixel to its right (matrix_rows[r, c+1]). If matrix_rows[r, c] is 0, its run length is 0. This process is vectorized across all rows.
- This single helper can then be used to find run lengths in all four cardinal directions:
  - Right: Directly apply _scan_runs_rowwise_left_to_right(region_mask).
  - Left: Flip the region_mask horizontally (xp.fliplr), apply the scan, and then flip the result back horizontally.
  - Down: Transpose the region_mask (so columns become rows), apply the scan, and transpose the result back.
  - Up: Transpose the region_mask, flip it horizontally (to prepare for a "leftward" scan in the transposed view, which corresponds to "upward" in original), apply the scan, unflip it, and transpose back.

2. Score Calculation:

- The original same_count(x, y, dx, dy) function returned the number of additional contiguous pixels in a given direction (e.g., 0 if only the starting pixel itself was part of the run in that direction). Let this be c_dir.
- Our new run-length calculation (C_dir) gives the total length of the run in that direction, including the starting pixel. So, C_dir = c_dir + 1.
- To match the original scoring logic, which was a product of these c_dir values (score = c_left * c_right * c_up * c_down), we will transform our calculated run lengths: c_dir = xp.maximum(0, C_dir - 1).
- The final score for each pixel will be the product of these four transformed directional counts: scores = (C_r-1) * (C_l-1) * (C_d-1) * (C_u-1) (where terms are maxed with 0).

3. Finding the Best Pixel:

- Once the scores array (same dimensions as the input region_mask) is computed, we find the pixel with the maximum score. xp.argmax(scores) will give the flattened index of the first occurrence of the maximum score.
- xp.unravel_index() converts this flat index back to 2D (y, x) coordinates.
- A fallback for an empty region_mask (sum of pixels is 0) returns the center of the mask, consistent with the original code.


This approach leverages CuPy's ability to perform array operations much faster than Python loops, especially for the scan-like operations and element-wise calculations.

Here is what we arrived at:

``` python

def find_stable_label_pixel(region_mask: xp.ndarray) -> tuple[int, int]:
    """
    Finds a 'stable' pixel within the True regions of the input mask.
    A stable pixel is one that has a maximal product of contiguous True pixels
    in the four cardinal directions (left, right, up, down), excluding itself.
    """
    h, w = region_mask.shape

    if xp.sum(region_mask) == 0:
        # No True pixels in the mask, return center of mask as fallback (x, y)
        return (w // 2, h // 2)

    # Helper function to calculate run lengths along rows (left-to-right)
    # For each '1', it counts how many consecutive '1's are to its right (inclusive).
    def _scan_runs_rowwise_left_to_right(matrix_rows: xp.ndarray) -> xp.ndarray:
        m, n = matrix_rows.shape # m = number of rows, n = length of rows
        counts = xp.zeros_like(matrix_rows, dtype=int)
        
        if n == 0: # Handle case where rows have zero length
            return counts
        
        # Ensure input is integer for accumulation logic (True becomes 1, False 0)
        current_matrix_int = matrix_rows.astype(int)
        
        # Initialize the last column: count is 1 if mask is 1, else 0.
        counts[:, n-1] = current_matrix_int[:, n-1]
        
        # Iterate from the second to last column down to the first
        for i in range(n-2, -1, -1):
            # Pixels in current column i that are '1' (as boolean)
            is_one_in_current_col = current_matrix_int[:, i].astype(bool)
            # If matrix_rows[r, i] is 1, count is 1 + count from matrix_rows[r, i+1].
            # If matrix_rows[r, i] is 0, count is 0.
            # The multiplication by is_one_in_current_col achieves the conditional reset.
            counts[:, i] = (counts[:, i+1] + 1) * is_one_in_current_col
        return counts

    # --- Calculate run lengths (C_dir) in four directions ---
    # These are total lengths including the current pixel if it's 1.

    # Counts_right (C_r)
    counts_r = _scan_runs_rowwise_left_to_right(region_mask)

    # Counts_left (C_l)
    counts_l = xp.fliplr(_scan_runs_rowwise_left_to_right(xp.fliplr(region_mask)))

    # Counts_down (C_d)
    mask_T = region_mask.T
    counts_d = _scan_runs_rowwise_left_to_right(mask_T).T

    # Counts_up (C_u)
    # This is equivalent to calculating "counts_left" on the transposed mask
    counts_u = xp.fliplr(_scan_runs_rowwise_left_to_right(xp.fliplr(mask_T))).T
    
    # --- Calculate scores based on original logic ---
    # Original logic: score = product of (count of *additional* neighbors in each direction, c_dir)
    # c_dir = C_dir - 1. These values must be >= 0.
    score_val_r = xp.maximum(0, counts_r - 1)
    score_val_l = xp.maximum(0, counts_l - 1)
    score_val_d = xp.maximum(0, counts_d - 1)
    score_val_u = xp.maximum(0, counts_u - 1)

    scores = score_val_r * score_val_l * score_val_d * score_val_u
    # Scores will be 0 where region_mask is 0, because for such pixels,
    # C_dir would be 0, making C_dir - 1 negative, then max(0, negative) = 0.

    # Find the flat index of the first occurrence of the maximum score
    flat_idx = xp.argmax(scores)
    
    # Convert flat index to 2D coordinates (row, col) which is (y, x)
    best_y_xp, best_x_xp = xp.unravel_index(flat_idx, scores.shape)

    # Return as (x, y) tuple of Python ints
    return (int(best_x_xp.item()), int(best_y_xp.item()))
```

### But wait... there's more! 

While this version is faster than the initial version, we find - to my surprise - that since we've made the switch to use CuPy when possible, that the GPU-accelerated version now runs ***slower*** than its CPU equivalent; that is, the NumPy version is faster than its CuPy counterpart. In fact, my i9-10980HK ran a stable label benchmark looping 300 times on a 1000x1000 array ~50% populated with 1's in roughly 1/10 of the time it took my RTX-2070 Super to run the same benchmark. In a Google Colab environment, the two-core Xeon performed the benchmark 5x faster than its Tesla T4 GPU. Why is this and what can we do about it?

1. **Overhead of GPU Kernel Launches vs. Workload per Kernel**:
- The Loop in _scan_runs_rowwise_left_to_right: This is the most likely culprit. The function contains a Python for loop:
``` python
for i in range(n-2, -1, -1):
    is_one_in_current_col = current_matrix_int[:, i].astype(bool)
    counts[:, i] = (counts[:, i+1] + 1) * is_one_in_current_col
```
When xp is CuPy, each iteration of this Python loop issues separate operations on GPU arrays (slicing, astype, arithmetic). For an array width/height (n) of 1000, this loop runs nearly 1000 times. This means roughly 1000 sequences of small GPU kernels are being launched from Python.

- **Kernel Launch Latency**: Launching a kernel on the GPU has a certain amount of overhead (latency). If the actual work done by each kernel is very quick (which it might be for simple operations on 1D slices of 1000 elements), this launch latency can dominate the execution time.
- NumPy, being implemented in C, can execute similar iterative logic over arrays within highly optimized, compiled C loops without the Python interpreter overhead for each step of the scan. This can be much more efficient for this type of operation if the parallelism within each step isn't massive enough to hide GPU latencies.

2. **Nature of the Algorithm (Sequential Dependencies)**:
- The scan operation (_scan_runs_rowwise_left_to_right) has an inherent sequential dependency: calculating counts[:, i] depends on counts[:, i+1]. While operations on the slices within each iteration are parallelized across the slice's elements, the overall scan across the i dimension is iterative. GPUs excel when there's massive data parallelism with fewer sequential steps.

3. **Memory Operations and Type Casting**:
- astype(int) and astype(bool): Inside the loop, current_matrix_int[:, i].astype(bool) is called in each iteration. current_matrix_int itself is created via matrix_rows.astype(int). These repeated type conversions on array slices create temporary arrays and involve memory operations. For CuPy, this means new GPU memory allocations/operations and kernel calls for the casts. The overhead might be more pronounced for CuPy per call from Python than for NumPy's internal C implementation.

4. **CPU Strengths**:
- **High Clock Speeds and IPC**: The i9-10980HK is a fairly powerful CPU. For tasks that don't perfectly map to the GPU's massively parallel architecture or are bottlenecked by sequential Python control, a fast CPU can outperform a GPU.
- **Cache Hierarchy**: Modern CPUs have sophisticated cache hierarchies. If the working set for each step of the NumPy operation fits well within these caches, access can be extremely fast. 1MB (for a 1000x1000 uint8 array) fits well within the i9's on-chip cache.

5. **Small Work Items in the Python Loop**:
- Even though the entire array is 1 million elements, the operations inside the Python loop in _scan_runs_rowwise_left_to_right are on slices (e.g., counts[:, i+1] which is a 1D array of HEIGHT or WIDTH elements). If these slices are processed very quickly by a single GPU kernel, the Python dispatch time becomes dominant.

In summary, the repeated invocation of CuPy operations on array slices from a Python loop within our scan function is the most probable reason for the GPU being slower. Each call has an overhead, and for ~1000 iterations per scan, and 4 scans per find_stable_label_pixel call, this adds up significantly more for the GPU version than for NumPy's highly optimized internal C loops.

In addition to the overhead of 1000 separate kernel launch sequences, inside _scan_runs_rowwise_left_to_right, operations like counts[:, i] access columns of the counts array. When the arrays are stored in row-major order (C-contiguous, default for NumPy/CuPy), accessing a column involves strided memory access (jumping width elements to get to the next element in the column). GPUs achieve best memory bandwidth with coalesced memory access (threads in a warp accessing contiguous memory locations). Strided access can be significantly slower and underutilize memory bandwidth.

So, the goal is to give the GPU a larger chunk of work to do with fewer interruptions from the Python interpreter. How do we do this? 

Gemini suggested a custom CUDA kernel, which sounded daunting and perhaps overkill for a command-line paint-by-numbers app. But then I remembered Numba, which I have never used and in fact only learned about when searching some unrelated CUDA error message and at the time just made a mental note to learn what it is. So, what is it?

To quote from the Numba "5-Minute Guide":
> Numba is a just-in-time compiler for Python that works best on code that uses NumPy arrays and functions, and loops. The most common way to use Numba is through its collection of decorators that can be applied to your functions to instruct Numba to compile them. When a call is made to a Numba-decorated function it is compiled to machine code “just-in-time” for execution and all or part of your code can subsequently run at native machine code speed!
>
>Out of the box Numba works with the following:
OS: Windows (64 bit), OSX, Linux (64 bit). Unofficial support on *BSD.
Architecture: x86, x86_64, ppc64le, armv8l (aarch64), M1/Arm64.
GPUs: Nvidia CUDA.
CPython
NumPy 1.22 - 1.26

**Note: the Numba CUDA target is deprecated and is now maintained in the NVIDIA package numba-cuda, but docs have not yet been updated.**

Awesome, but it still sounds like there may be a steep learning curve to go from CuPy to a custom CUDA kernel, Numba JIT or otherwise. So.. what do we do?

The core idea is to take the logic from the Python loop within _scan_runs_rowwise_left_to_right and move it into a function that Numba can compile into a CUDA kernel. This kernel will then be launched once from Python, and the GPU will execute the scan for all rows (or many rows) in parallel, without the Python interpreter being involved in each step of the scan.

The numba documentation gives this example:
``` python
@cuda.jit
def increment_by_one(an_array):
    pos = cuda.grid(1)
    if pos < an_array.size:
        an_array[pos] += 1
```

For our scan operation, we can parallelize by assigning each GPU thread to process one entire row of the input matrix, pretty much exactly following that example:

``` python
@cuda.jit(cache=True)
def scan_rows_kernel_for_gpu(matrix_in_gpu, counts_out_gpu, num_cols):
    pos = cuda.grid(1)
    if pos < matrix_in_gpu.shape[0]:
        if num_cols > 0:
            counts_out_gpu[pos, num_cols - 1] = matrix_in_gpu[pos, num_cols - 1]
            for i in range(num_cols - 2, -1, -1):
                if matrix_in_gpu[pos, i] == 1:
                    counts_out_gpu[pos, i] = counts_out_gpu[pos, i + 1] + 1
                else:
                    counts_out_gpu[pos, i] = 0
```

Then our find_stable_label_pixel() implementation becomes:

``` python
def find_stable_label_pixel(region_mask: xp.ndarray) -> tuple[int, int]:
    h, w = region_mask.shape
    if xp.sum(region_mask) == 0: return (w // 2, h // 2)
    
    def _scan_runs_rowwise_left_to_right(matrix_rows: xp.ndarray) -> xp.ndarray:
        num_rows, num_cols = matrix_rows.shape
        counts = xp.zeros_like(matrix_rows, dtype=xp.int32)
        if num_cols == 0: return counts
        if GPU_ENABLED and xp.__name__ == 'cupy':
            matrix_for_kernel = matrix_rows.astype(xp.uint8) if matrix_rows.dtype == bool else matrix_rows
            threads_per_block = 256
            blocks_per_grid = (num_rows + (threads_per_block - 1)) // threads_per_block
            scan_rows_kernel_for_gpu[blocks_per_grid, threads_per_block](matrix_for_kernel, counts, num_cols)
        else:
            matrix_int = matrix_rows.astype(int)
            counts[:, num_cols - 1] = matrix_int[:, num_cols - 1]
            for i in range(num_cols - 2, -1, -1):
                counts[:, i] = (counts[:, i + 1] + 1) * matrix_int[:, i]
        return counts
    counts_r = _scan_runs_rowwise_left_to_right(region_mask)
    counts_l = xp.fliplr(_scan_runs_rowwise_left_to_right(xp.fliplr(region_mask)))
    mask_T = region_mask.T
    counts_d = _scan_runs_rowwise_left_to_right(mask_T).T
    counts_u = xp.fliplr(_scan_runs_rowwise_left_to_right(xp.fliplr(mask_T))).T
    score_val_r = xp.maximum(0, counts_r - 1)
    score_val_l = xp.maximum(0, counts_l - 1)
    score_val_d = xp.maximum(0, counts_d - 1)
    score_val_u = xp.maximum(0, counts_u - 1)
    scores = score_val_r * score_val_l * score_val_d * score_val_u
    flat_idx = xp.argmax(scores)
    best_y_xp, best_x_xp = xp.unravel_index(flat_idx, scores.shape)
    return (int(best_x_xp.item()), int(best_y_xp.item()))
```

And, after installing numba-cuda12x to match my RTX2070's CUDA 12.9, we see a 15x performance improvement in our GPU path, making it now outperform our prior GPU optimization attempt by 1500%, and the CPU version by 50%. I'm happy with this.

I hope this helps someone else discover the joy of Numba and JITting a CUDA kernel in Python using numba-cuda. Thanks to Gemini 2.5 Pro for the help!