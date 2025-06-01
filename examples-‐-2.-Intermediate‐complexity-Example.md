### So now that we've seen a [Basic Usage Example](https://github.com/scottvr/pbngen/wiki/examples-%E2%80%90-Basic-Example) let's explore a slightly more complex input image, along with some more advanced usage of options.

`maximo-clippy.png`

![Input image of "maximized" paperclip](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-clippy.png)

You'll see that this image has a little more detail than the "dummy" image we used for the Basic Example. We'll want to use more colors, and probably want to specify the size of canvas we'll want to paint him to. Let's try:

``` bash
python pbngen.py \
    maximo-clippy.png maximo-6-out \
    --canvas-size 5x7in \
    --complexity beginner \
    --num-colors 6 \
    --font-size 10 \
    --dpi 150 
```

The `-y` option tells pbngen to overwrite any existing files in the output directory `maximo-6-out`, we've specified a canvas size of 5x7", a font-size of 10 and a DPI of 150. This image is not too complex so we'll use sensible defaults with `--complexity beginner` for any unspecified options. Our output files:

This time we have a new one we didn't see before in our output directory,

`input-canvas_scaled.png`

![](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-6-out/input-canvas_scaled.png)

Boy, that's pretty big and depending on your display's DPI it may look huge, but its print size at 150 DPI will be 5" by 7", as we specified.

`pbn_guide-ncolor_quantized.png`

![](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-6-out/pbn_guide-ncolor_quantized.png)

As with before, we have the "guide" image, that should show us what our completed PbN canvas will look like after painting.

Next, we have our palette swatch:

`palette-pbn_legend.png`

![6-color palette swatch](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-6-out/palette-pbn_legend.png)

And our canvas:

`raster-pbn_canvas.png`

![raster canvas](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-6-out/raster-pbn_canvas.png)

`vector-pbn_canvas.svg`

![vector canvas](https://github.com/scottvr/pbngen/blob/b936fd1a1cbfadb00046156a7ec15cada8f73acb/assets/maximo-6-out/vector-pbn_canvas.svg)