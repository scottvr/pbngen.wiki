### Here we will use a complex and "busy" input image, of two cats on a stripey/textured couch, with many colored quilts, frames, and tchotchkes in the background. 

The owner of the cats requested the output should take a hint from the PbN kits of the 1970's in its painterliness and palette. Luckily, the input image's palette contained colors not requiring any massaging to get that look. :-)

source image `rachels_cats.jpg` (Bonnie & Clyde)

![Rachel's cats, Bonnie and Clyde](https://github.com/scottvr/pbngen/blob/ca93455977611d82fece8e9289d86bbfc05e33c7/assets/rachels_cats.jpg)

Command-line used:
``` bash 
python pbngen.py \
    rachels_cats.jpg \
    rachels_cats-out \
    --canvas-size 8x6in \
    --dpi 150 \
    --preset  master \
    --font-size 10 \
    --filter smooth \
    --enable-stable-font-scaling \
    --min-scaling-font-size 6 \
    --label-color #88ddcc \
    --no-cruft \
    -y
```

The above command will result in a 24 color palette and corresponding swatch.

`palette-pbn_legend.png`

![palette](https://github.com/scottvr/pbngen/blob/ca93455977611d82fece8e9289d86bbfc05e33c7/assets/rachels_cats-out/palette-pbn_legend.png)

And for this one, I colored the labels a bit greener than the outlines' "pbn blue" color, and used dynamic font scaling to make the fonts a size 10 where it could fit them, then iteratively reduce the size (down to a minimum of 6) until it can fit a label in the smaller areas.

Its smoothed and color-quantized guide (what the painting should look like when completed):

`pbn_guide-ncolor_quantized.png`

![PbN Guide](https://github.com/scottvr/pbngen/blob/ca93455977611d82fece8e9289d86bbfc05e33c7/assets/rachels_cats-out/pbn_guide-ncolor_quantized.png)

The resulting canvas:

`raster-pbn_canvas.png`

![raster canvas](https://github.com/scottvr/pbngen/blob/ca93455977611d82fece8e9289d86bbfc05e33c7/assets/rachels_cats-out/raster-pbn_canvas.png)

And its SVG counterpart:

`vector-pbn_canvas.svg`

![vector canvas](https://github.com/scottvr/pbngen/blob/ca93455977611d82fece8e9289d86bbfc05e33c7/assets/rachels_cats-out/vector-pbn_canvas.svg)

