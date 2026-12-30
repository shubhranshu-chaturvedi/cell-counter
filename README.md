# cell-counter

Counting nuclei in a microscopy image in two ways and comparing them. A small local model (Qwen2.5-3B-Instruct) runs the tools and writes the summary. No API key is needed.

## Image

skimage.data.human_mitosis(), a public sample image of 512x512 pixels. It is not my own data and not stem cells.

## Methods

Method 1 is Otsu threshold followed by watershed. I tried min_distance from 4 to 12 because this setting decides how much touching nuclei get split.

Method 2 is Cellpose, pretrained, used as it is.

## Check with hand counts

I counted two quarters of the image by hand (top-left and bottom-left).

| quarter | hand | watershed (min_distance 6) | cellpose |
|---|---|---|---|
| top-left | 50 | 50 | 50 |
| bottom-left | 85 | 75 | 86 |

Total difference from my hand counts: watershed 10, cellpose 1.

Whole image: watershed gives 333 (min_distance 4), 292 (8), 275 (10), 269 (12). Cellpose gives 333.

Cellpose is a widely used model trained on a large and varied set of images, so I used it as a default here. That is about Cellpose in general. For this image, only my hand counts tell how it did, and it matched them better than watershed at min_distance 6.

## Agent

Qwen2.5-3B-Instruct calls four tools: load the image, count with watershed, count with cellpose, and compare with my hand counts. The small model sometimes skips a tool, so the code runs any missing one. The table and the totals are calculated in code. The model only rewrites the final summary.

## Limits

Only 2 of the 4 quarters are hand counted, and only by me. The image is a public sample, so this says nothing about stem cells. The watershed result changes a lot with min_distance.

## Run it

Open cell_counter.ipynb in Colab, choose a T4 GPU runtime and run all cells. The first run downloads about 6 GB for the model.
