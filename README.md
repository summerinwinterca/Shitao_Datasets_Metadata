1. Overview

This repository provides metadata and caption records for a collection of 50 digital images of artworks by Shitao (石涛), assembled for research on generative AI-assisted virtual restoration and style-related LoRA training.

The repository documents the image sources, image dimensions, copyright information, and different versions of image captions used in the preparation of training datasets.

It contains metadata and caption CSV files only. The original image files and trained LoRA models are not distributed in this repository.

2. Repository Contents

The repository contains four CSV files:

Shitao_Artwork_Dataset_Metadata.csv

Records source information, artwork details, image dimensions, and copyright information for 50 Shitao artwork images.

Shitao_Caption_15Images_768x768.csv

Contains captions for a subset of 15 images, generated using WD14 and subsequently reviewed and manually revised. The images were prepared at 768 × 768 pixels.

Shitao_Caption_15Images_noMounting.csv

Contains captions for the same 15 images, generated using BLIP and subsequently reviewed and manually revised. Non-artwork areas, such as mounting, were cropped while largely retaining the original artwork dimensions and aspect ratios.

Shitao_Caption_50Images_768x768.csv

Contains captions for all 50 images, generated using BLIP and subsequently reviewed and manually revised. The images were prepared at 768 × 768 pixels.

3. Image Sources and Preprocessing

The 50 artwork images were accessed through Artstor. The metadata CSV records the corresponding source information, collecting institutions, and copyright or rights statements as provided in the Artstor records.

Image dimensions recorded in Shitao_Artwork_Dataset_Metadata.csv refer to the artwork area, excluding mounting or other non-artwork areas where applicable.

Different image preprocessing approaches were used in preparing the caption datasets:

768 × 768 images: All 50 original images were non-square. Brime was used for automatic cropping to 768 × 768 pixels, with crop positions manually selected to retain compositions and visual elements relevant to the structure of traditional Chinese painting.

Images without mounting: Non-artwork areas, such as mounting, were cropped while largely retaining the original artwork dimensions and aspect ratios.

These approaches represent different image preparation configurations used in the experiments.

4. Caption Generation

Initial image captions were generated using two automated image captioning approaches:

WD14: Used for the 15-image, 768 × 768 dataset.

BLIP: Used for the 15-image dataset with mounting removed and the 50-image, 768 × 768 dataset.

The automatically generated captions were subsequently reviewed and manually revised to better describe the visual content of the artworks.

The caption CSV files represent different captioning and image preprocessing configurations. They should not be interpreted as interchangeable caption versions produced under identical conditions.

5. Use in LoRA Training

The image and caption data documented in this repository were used in experiments involving LoRA training.

Different subsets of the 50-image collection were used, including 15, 25, 45, and 50 images. The smaller subsets were selected from the 50-image collection, with selection sometimes guided by visual consistency, such as similarities in brushwork or subject matter.

Image preprocessing and caption configurations also varied across experiments. Consequently, the four CSV files document selected data preparation configurations and do not represent every combination of images, captions, and preprocessing settings used during training.

6. Copyright and Terms of Use

The artworks represented in this repository belong to collections held by different institutions. Images were accessed through Artstor, and the corresponding copyright and rights statements provided in Artstor records are documented in Shitao_Artwork_Dataset_Metadata.csv.

The repository does not redistribute the original image files. The inclusion of source metadata and copyright statements does not grant additional rights to access, reproduce, redistribute, or use the images for AI training.

Users are responsible for consulting the original source records and the applicable copyright and terms of use before accessing or using any images.

7. Citation

If you use this repository in your research, please cite the repository: 
XXX(2026). Shitao Datasets Metadata [Data set]. GitHub. https://github.com/summerinwinterca/Shitao_Datasets_Metadata
