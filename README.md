# How Much of a Photo Can You Throw Away?

![Our dog photograph at ranks 5, 20, and 50, alongside the original](figures/hero.png)

**Our 600 x 800 dog photograph needs 31.15 times fewer stored values at rank 11 with 9.89% relative error. Tilting a striped image by just 5 degrees increases the storage needed for a 5% error target by a factor of 69.**

## The question

How much image information can we discard while preserving a recognizable picture? We studied the trade-off between storage and approximation error, and why images that look similarly simple can compress very differently.

## The idea

A grayscale image is a matrix of brightness values. The singular value decomposition (SVD) writes that matrix as a sum of rank-one pieces, ordered by their singular values:

$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots.$$

Keeping the first $k$ terms gives $A_k$. Instead of storing $mn$ pixel values, we store $k(m+n+1)$ values in the truncated factors. The Eckart-Young theorem says this approximation has the smallest Frobenius error among matrices of rank at most $k$.

We measure relative error with

$$\frac{\|A-A_k\|_F}{\|A\|_F} = \sqrt{\frac{\sum_{i>k}\sigma_i^2}{\sum_i\sigma_i^2}},$$

and define the storage ratio as $mn/[k(m+n+1)]$. A ratio greater than 1 saves values; a ratio below 1 uses more values than the original matrix.

## Results

1. **Higher rank preserves detail but reduces storage savings.** Our dog photograph at rank 20 uses 17.13 times fewer values with 7.51% error; rank 50 uses 6.85 times fewer values with 4.54% error. Notebook 05 produces the hero figure and prints the results. For the 512 x 512 camera image, rank 21 is the smallest rank meeting a 10% error target, with 12.18 times fewer values. Notebook 03 compares the camera and text images below.

   ![Relative error against rank and storage ratio for camera and text images](figures/error_vs_ratio.png)

2. **Repeating rows compress well; tilted boundaries can require many more components.** At a 5% error target, horizontal stripes need rank 1 while stripes tilted by 5 degrees need rank 69. A normal checkerboard needs rank 2, compared with rank 95 for a 5-degree tilted checkerboard. Random noise needs rank 198 and has a storage ratio of 0.65, so its factors are larger than the original matrix. Notebook 04 contains these experiments.

   ![Rank needed for 5% relative error as stripes rotate from 0 to 90 degrees](figures/angles.png)

The numerical results above use unclipped SVD approximations. The hero figure reports error after clipping display values to [0, 255], following the milestone example; notebook 05 prints both errors. Clipping may change rank, so the storage ratio always refers to the truncated factors before clipping.

## Limitations

- Relative Frobenius error measures total pixel differences, not readability or human perception. Thin text strokes can disappear even at a relatively small numerical error.
- Storage ratios count numerical values, not PNG or JPEG file bytes. Original pixels and floating-point SVD factors can use different numbers of bytes per value. This project does not implement an image file codec.
- The best rank depends on the image, its size, and the chosen error target. A fixed rank such as 50 is not equally effective for every image.
- Our source photograph was supplied as WebP. Saving the resized grayscale pixels as PNG avoids further lossy encoding but does not recover detail lost earlier.

## How to run it

Open a notebook below, click **Open in Colab**, then choose **Runtime -> Restart and run all**. Each notebook locates or clones this repository and loads committed data without an upload prompt. A fresh Colab session needs internet access to clone the repository. The Colab links target `main`, so repository changes must be merged there first.

| Notebook | What it shows |
| --- | --- |
| [01: Images as matrices](notebooks/01_image_as_matrix.ipynb) | Pixel arrays, color channels, arithmetic, and rank |
| [02: SVD approximations](notebooks/02_svd_approximation.ipynb) | Reconstruction and the effect of truncating singular values |
| [03: Measuring compression](notebooks/03_measuring_compression.ipynb) | Storage ratios, error targets, and image quality |
| [04: Which images compress well?](notebooks/04_which_images.ipynb) | Repeated patterns, angles, noise, and color |
| [05: Hero figure](notebooks/05_hero_figure.ipynb) | Our dog photograph at three compression levels |

For a local run, use Python 3.12 and install `requirements.txt` in your notebook environment. All six shared mathematical functions are in [`src/compress.py`](src/compress.py). Notebooks 02-05 import them rather than maintaining separate implementations. Figures are saved directly to `figures/`.

To execute all five notebooks in separate fresh kernels and regenerate the figures:

```bash
python -m pip install -r requirements-dev.txt
python scripts/verify_notebooks.py
```

The included GitHub Actions workflow runs the same check on pushes and pull requests. The automated check supplements the final Colab run and outside-person stranger test.

## Data and references

- [`data/my_photo.png`](data/my_photo.png): dog photograph taken by Ashwin Sakthivel on December 2, 2026, at 11:00 a.m.; converted to grayscale and resized to 800 x 600 pixels. See [`data/README.md`](data/README.md).
- Sample images: [`skimage.data`](https://scikit-image.org/docs/0.25.x/api/skimage.data.html). The camera and text samples are distributed with scikit-image; the astronaut photograph is credited to NASA. See scikit-image's [data directory and attribution notes](https://github.com/scikit-image/scikit-image/tree/v0.25.2/skimage/data). scikit-image software is BSD licensed; sample image credits and terms are documented by the project.
- Stripe, checkerboard, disk, and noise images are generated by notebook 04. Noise uses a fixed random seed of 0.
- C. Eckart and G. Young (1936), *The approximation of one matrix by another of lower rank*, Psychometrika 1, 211-218.

## Use of AI tools

Generative AI was used to assist with earlier milestones. For this final milestone, ChatGPT/Codex helped review the assignment and repository, consolidate imports, replace interactive image loading, update notebook explanations, prepare the hero figure and README, and add reproducibility checks. AI assistance does not replace the group's responsibility to review the mathematics, code, numerical results, and written explanations.

## About

Ashwin Sakthivel, Idonna Collins, Drew Carter, and Neya Murugesan. MATH 344L, University of South Carolina, Fall 2026.
