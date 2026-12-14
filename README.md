# Figure 3 Explorer

Interactive version of Figure 3 (working memory): VGG-16 IT, AlexNet and CORnet-S decoder
(last layer of each), rolling averages split at 0 (20% window, 2% step per side), with VGG-16's
fitted curve. Switch between the rescaled axis (each model's rolling-average range mapped onto
VGG-16's, per side) and each model's native similarity axis.

The site is a single self-contained `index.html` with the data embedded inline.

## Updating

Rebuild with `build_figure3_rescaled_native_html.py` in the analysis folder, copy
`figure3_alt_models_rescaled_native.html` here as `index.html`, then commit and push.
