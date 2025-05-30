### We'll start with a very basic input image.

`dummy_input.png`

![dummy_input.png - an image of a green circle over a red square on a purple background](https://github.com/scottvr/pbngen/blob/d861cbc70cd1a9f97d8dc8503be68a010f0a8813/assets/dummy_input.png)

Let's run pbngen with the following options; since we know there are only three colors in the input image, we'll tell it to use an output palette of `--num-colors 3`.

`pbngen dummy_input.png dummy_out --num-colors 3`

In the `dummy_out` directory we specified we will find four output files. 

This first one is a good representation of what your painted PbN canvas should look like when completed:

`pbn_guide-ncolor_quantized.png`

![PbN guide output file](https://github.com/scottvr/pbngen/blob/d861cbc70cd1a9f97d8dc8503be68a010f0a8813/assets/dummy_out/pbn_guide-ncolor_quantized.png)

Because our input image was so simple, you'll see that this image looks mostly exactly like the input image. We did not supply an input palette (say, of colors of paint we have on hand) nor did we specify a print canvas size, so the image is identical.

Next let's look out the output palette swatch image:

`palette-pbn_legend.png`

![Output palette swatch](https://github.com/scottvr/pbngen/blob/d861cbc70cd1a9f97d8dc8503be68a010f0a8813/assets/dummy_out/palette-pbn_legend.png)

You'll find this palette is arranged in descending order of pixels used, or said another way, the paint coverage area for each color.

So now we look at the main event - the actual paint-by-number canvas image, suitable for printing and painting over. This one is the raster (PNG) version:

`raster-pbn_canvas.png`

![Raster PbN canvas for dummy_input.png](https://github.com/scottvr/pbngen/blob/d861cbc70cd1a9f97d8dc8503be68a010f0a8813/assets/dummy_out/raster-pbn_canvas.png)

There is one additional file, the SVG (scalable vector graphic) version of the output canvas. This should look essentially identical to the raster version above, but as this one is a vector graphic, it will generally scale up better and is what you'd typically want to send to a printer. The raster version is typically quicker to preview, though.

`vector-pbn_canvas.svg`

![SVG of output canvas image for dummy_input.png](https://github.com/scottvr/pbngen/blob/d861cbc70cd1a9f97d8dc8503be68a010f0a8813/assets/dummy_out/vector-pbn_canvas.svg)