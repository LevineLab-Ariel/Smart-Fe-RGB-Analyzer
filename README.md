# Smart Fe-RGB Analyzer

A browser-based tool for estimating Fe(III)-equivalent concentrations from image RGB measurements using a linear calibration model.

## Features

- Read the mean and standard deviation of the R, G, and B channels in a centered image region.
- Choose Average RGB (the default), R, G, B, or luminance as the analytical signal.
- Enter a validated linear calibration equation or fit a line from measured standards.
- Capture repeated spots and review their estimated concentration, SD, and RSD.
- Enter an optional reference concentration to display direct recovery (`measured concentration / reference concentration × 100%`).
- Copy a TSV report or download an Excel report. If the online Excel library is unavailable, the download falls back to TSV.

## How to use

1. Open `index.html` in a browser.
2. Select the signal and activate your validated calibration equation, or capture standards and fit a model.
3. Upload a photo. Pan and zoom until the spot is centered in the square region of interest (ROI).
4. Capture each spot, then store the group to summarize repeated measurements.
5. Copy or download the report.

The displayed equation `Y = −4.2120C + 82.561` and concentration range `0–10` are the values prefilled in this HTML file. Check that the signal, equation, range, and concentration unit match your experiment before using the calculated concentrations.

## Image measurement note

This version measures a **60 × 60 pixel region on the displayed browser canvas**. Zooming changes which source-image pixels fall inside that region. Use the same browser and image-display procedure for standards and samples. This version does not provide the original-image-pixel ROI or blank-subtracted spike recovery used by the separate Amiloride–Hg(II) analyzer.

**Developed by Jiawei Liu in the Levine Research Group at Ariel University.**

