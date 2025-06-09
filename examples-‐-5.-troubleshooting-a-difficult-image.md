Sometimes some combination of input file size and processing/output options can result in a final output that is unsatisfying due to some missing detail, too much detail, or in some cases as we will work through here, the initial result is indiscernible nonsense or apparently even nothing.

Our input image will be a very simple b&w low-detail logo:

`amd-logo-black.png`

![amdg logo](https://github.com/scottvr/pbngen/blob/3afcf181ed3b364b3a81ba78b64844435f1cc286/assets/amdg-logo-black.png)

You can see that the image above is not exactly a crisp vector logo (of course, I mean above and beyond the fact that it is a raster image) and it's kinda "sloppy" in some places. Nevertheless and perhaps even because of this, it is what we wish to paint.

So let's try with a simple command:
``` bash
python pbngen.py amdg-logo-black.png amdg-out 
```

And what does that get us?

`pbn-guide_ncolor_quantized.png`

![pbn-guide_ncolor_quantized.png](https://github.com/scottvr/pbngen/blob/3afcf181ed3b364b3a81ba78b64844435f1cc286/assets/amdg-out/amdg-out-bad/pbn-guide_ncolor_quantized.png)

Hey neat! Our quantized image actually got cleaned up a bit for us. 

Let's see what else we got:

`pbn-palette_legend.png`

![pbn-palette_legend.png](https://github.com/scottvr/pbngen/blob/3afcf181ed3b364b3a81ba78b64844435f1cc286/assets/amdg-out/amdg-out-bad/pbn-palette_legend.png)

Well that palette is perhaps a bit unexpected. Let's dissect what's happening: It's a 12 color palette because we didn't specify a `--preset` or a `--num-colors`. But even so, we might not have anticipated our palette would have all of those different shades of gray. After all, it looks like it's just two colors: black and white.  Inspection of the source (`amdg-logo-black.png`) PNG file itself will show that although for all practical purposes it is a black-and-white (1-bit) image, the PNG uses a 32-bit palette meaning in theory the image could contain nearly 4.3 billion different shades (this is actually 24-bit color plus another 8-bit alpha channel for transparency) which certainly means that the image was not created/saved efficiently. But we don't want to manually pre-process the image if we don't have to, and at this point we already know we should probably re-run it with a --num-colors option so let's put a pin in that for a moment and look at the remaining files.

`pbn-raster_canvas.png`

![pbn-raster_canvas.png](https://github.com/scottvr/pbngen/blob/3afcf181ed3b364b3a81ba78b64844435f1cc286/assets/amdg-out/amdg-out-bad/pbn-raster_canvas.png)

Well, that's certainly underwhelming. To my human eyes, this looks like a blank white image, and not a light-blue-on-white paint-by-number guide. The vector (SVG) pbn canvas looks just as empty. So what can we do?

Well, we already discussed that we don't need or want all of those colors so lets both reduce the input image's number of colors to a reasonable 8-bit (256 color RGB) palette and further tell pbngen that we only want two paint colors in our final image. Further let's add the `beginner` `--preset` to the command since it is a simple image and we don't want to clutter it with too many label numbers.

``` bash
python pbngen.py amdg-logo-black.png amd-out -y --bpp 8 --num-colors 2 --preset beginner 
```

And now let's check out the new palette:

![pbn-palette_legend.png](https://github.com/scottvr/pbngen/blob/f9c277460fc176f820d051be70cda457407036a3/assets/amdg-out/amdg-out-better/pbn-palette_legend.png)

Ah, that's better. 

And what does our pbn guide look like; is it still blank?

`pbn-raster_canvas.png`

![pbn-raster_canvas.png](https://github.com/scottvr/pbngen/blob/f9c277460fc176f820d051be70cda457407036a3/assets/amdg-out/amdg-out-better/pbn-raster_canvas.png)

It's not blank and it looks pretty good! However, I think we can still do better. Notice in the letter 'A' there is an unlabeled area. Sure, it would be obvious to the person painting it since we're only working with two colors, but let's see if we can get that area labeled correctly.

So let's try adding some more stuff to our command-line, mostly we're going to focus on the print canvas size and its resolution in DPI (dots-per-inch), but I'll add some others relating to the font scaling, the font tiling strategy, and just for the sake of making it clear on the computer screen, we'll change the label color to black.

``` bash
python pbngen.py amdg-logo-black.png amd-out -y --bpp 8 --num-colors 2 --dpi 300  --canvas-size 5x5in --preset beginner --label-strategy stable --enable-stable-font-scaling --min-scaling-font-size 5 --font-size 14 --no-cruft --label-color #000000
```

And now we see that we have all of our areas labeled (this time with the 'stable' tiling strategy instead of a blanket quincunx (diagonal) pattern.

`pbn-raster_canvas.png`

![pbn-raster_canvas.png](https://github.com/scottvr/pbngen/blob/f9c277460fc176f820d051be70cda457407036a3/assets/amdg-out/amdg-out-best/pbn-raster_canvas.png)

And the scalable vector graphic file for good measure:

`pbn-vector_canvas.svg`

![pbn-vector_canvas.svg](https://github.com/scottvr/pbngen/blob/f9c277460fc176f820d051be70cda457407036a3/assets/amdg-out/amdg-out-best/pbn-vector_canvas.svg)

And there you have it, from a frustratingly empty result to a perfect pbn guide with just a few command-line options and no manual image pre-processing.