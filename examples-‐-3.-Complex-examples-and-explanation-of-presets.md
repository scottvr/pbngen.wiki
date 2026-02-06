
### Here we will use one of the painterly filters, creating a complex pbn canvas which we will variously fill with palette index overlays and explain how the presets work. A lot will be covered but this is where you'll really learn to leverage the power of the command-line options.

`our source image, skull_render.png`

![skull render](https://github.com/scottvr/pbngen/blob/7794122fec07900b680fbe97ad0daaa17de632c6/assets/skull_render.png)

That would be quite difficult to fit visible palette index numbers, so doesn't make a good paint-by-number candidate. What if we first pass it through one of our `painterly` filters? This command-line is going to be the biggest so far, but each option will be explained as we go along:

``` bash
python pbngen.py \
    skull_render.png \
    skull-med-24-8-3-diag-out \
    --canvas-size 12x12in  \
    --font-size 8 \
    --dpi 72 \
    --filter painterly-med  \
    --preset master \
    --bpp 8 \
    --no-frequency-sort-palette \
    --num-brushes 3 \
    --brush-size 24 \
    --brush-step 8 \
    --label-strategy diagonal \
    --num-colors 4
```

You see that we have restricted our output to a four color palette with `--num-colors 4`. Our resultant palette:

`palette-pbn_legend.png`

![palette legend](https://github.com/scottvr/pbngen/blob/7794122fec07900b680fbe97ad0daaa17de632c6/assets/skull-med-24-8-3-diag-out/palette-pbn_legend.png)

And we have requested the `painterly-med` filter, with options `--num-brushes 3`, `--brush-size 24`, and `--brush-step 8`. After the painterly filter and color quantization our input image looks like this:

`input-bpp_quantized.png`

![Input image, filtered](https://github.com/scottvr/pbngen/blob/7794122fec07900b680fbe97ad0daaa17de632c6/assets/skull-med-24-8-3-diag-out/input-bpp_quantized.png)

We have also passed to it the `master` complexity preset, and overridden one of the preset settings - `label-strategy` - with `diagonal`. Our resultant PBN canvas looks like this:

`raster-pbn_canvas.png`

![raster-pbn_canvas.png](https://github.com/scottvr/pbngen/blob/7794122fec07900b680fbe97ad0daaa17de632c6/assets/skull-med-24-8-3-diag-out/raster-pbn_canvas.png)

Wow! That's quite a lot. It's detailed, and there are tons of labels fit nicely within the color regions. What if we had elided the `label-strategy` override? Well, by default when including the `--preset master` option, only one label digit per region is included. This can allow for confusion - sometimes the label is hard to immediately see, sometimes one might paint over it, and if other region boundary lines have been painted over it can be difficult to discern without referencing the input images what color goes where if you've gotten to this state. Still, if you are a `master`, perhaps you don't want so many blue digits cluttering your canvas (digits which all should and must be painted over thoroughly) so without specifying the `diagonal` strategy, and having included the `master` preset, our output would look like this:

`raster-pbn_canvas.png`
![raster canvas stable](https://github.com/scottvr/pbngen/blob/838090f743cca8b578bd3647e4cf25489797140a/assets/skull-med-24-8-3-out/raster-pbn_canvas.png)

57 regions. 57 labels. Our previous version had over 5000 labels. But you might have noticed that the labels were indeed hard to see with only one per region. Well, we had also specified `--font-size 8` in our command-line. If we elide that option and allow the `master` preset's default (12) to come into play, our output labels are quite a bit more visible:

`raster-pbn_canvas.png`

![skull, font size 12](https://github.com/scottvr/pbngen/blob/ddb5cf2fa0f4d0c61454f7217dbb7af3260c469b/assets/skull-med-24-8-3-out/raster-pbn_canvas-font-size-12.png)

You may have also noticed that there seems to be fewer regions in this latest output. Good eye! That version has 23 regions and thus 23 labels. This isn't a result of our font-size change, though it is a result of our painterly filters being non-deterministic. That is, there is some bit of randomness to achieve that painterly look, so the number of regions will vary per invocation of pbngen with such a filter. This is where sometimes you will want to run it multiple times, with different output directories to save a few candidates and pick your favorite for printing and painting. 

Go on now and experiment a bit!

Update: here is a quick physical painting based on this tutorial, cheap brush, black and white paints, on regular printer paper. Just cuz I felt like all of this technical talk without any analog output was a bit empty.  


![physical painting from pbngen output](https://github.com/user-attachments/assets/3a1354e0-fe47-4ca4-a124-b6fdbe03cbfc)

If you paint something using pbngen, I'd love to see it!
