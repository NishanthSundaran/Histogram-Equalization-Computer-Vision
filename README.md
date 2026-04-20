# Histogram Equalization from Scratch

Manual implementation of global **histogram equalization** using the
PDF/CDF derivation — no `cv2.equalizeHist`, no library helpers beyond
`np.histogram`, `np.cumsum`, and `np.interp`. The goal was to understand
*why* histogram equalization stretches an image's intensity range, not
just call a one-line OpenCV function.

![Side-by-side comparison of an under-exposed sunset photograph before and after manual histogram equalization — detail returns in the sky and foliage.](docs/images/result.png)

## Algorithm

```
1. hist[k] = count of pixels with intensity k, for k in [0, 256)
2. pdf[k]  = hist[k] / total_pixels         # probability of intensity k
3. cdf[k]  = Σ_{i ≤ k} pdf[i]               # cumulative probability
4. For each pixel, remap:  g(x,y) = round( cdf[ f(x,y) ] × 255 )
```

The CDF acts as a monotone lookup that pushes bunched-up intensities
apart — if 90% of pixels live in `[0, 50]`, the CDF jumps steeply over
that range and stretches those pixels across a wider output range,
recovering contrast in dark regions.

Implementation uses `np.interp` for the remap so the mapping is
vectorised over the whole image:

```python
equalized = np.interp(image.flatten(), bins[:-1], cdf * 255) \
              .reshape(image.shape).astype(np.uint8)
```

## Test image

The notebook is applied to a strongly under-exposed sunset photograph
where most of the intensity mass sits near zero. The equalized output
spreads that narrow range across the full 0–255 gamut, pulling foliage
texture and cloud structure out of the near-black regions — as shown
in the banner above.

## Run

```bash
pip install -r requirements.txt
# Drop any under-exposed grayscale-able image into the repo root as input.jpg, then:
jupyter notebook histogram_equalization.ipynb
```

The notebook loads `./input.jpg` from the repo root and, if it's a
colour image, converts it to grayscale via the mean-of-channels before
equalization.

## Repo layout

```
.
├── histogram_equalization.ipynb   # the whole pipeline, one cell
├── requirements.txt
└── docs/
    └── images/
        └── result.png             # before/after comparison used in the README
```

## License

Apache-2.0.
