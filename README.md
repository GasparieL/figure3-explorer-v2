# Figure 3 and 4 Explorer

Interactive versions of Figures 3 (working memory) and 4 (long-term memory) for VGG-16 IT,
AlexNet and CORnet-S decoder (the last layer of each). Hover any rolling-average point to see
the triplet at the centre of that window.

- `index.html`: Figure 3 (WM) with VGG-16's fitted curve, rescaled or native axis.
- `figure4.html`: Figure 4 (LTM for WM samples, LTM for Visual Inputs) with VGG-16's curve.
- `rolling.html`: rolling averages only, VGG-16 vs each model, WM and LTM, with r and
  permutation p (same numbers as `rolling_average_correlation_rescaled.ipynb`).

Each page is self-contained, with the data embedded inline.

## Updating

In the analysis folder, rebuild the pages (`build_figure3_rescaled_native_html.py`,
`build_figure4_rescaled_native_html.py`, `build_rolling_comparison_html.py`), run
`build_explorer_site.py` to copy them here with the link bar, then commit and push.
