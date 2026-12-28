# Smart Fe-RGB Analyzer

A browser-based tool for estimating Fe(III)-equivalent concentrations from RGB measurements of paper-based sensors using a linear calibration model.

**[Open the analyzer](https://levinelab-ariel.github.io/Smart-Fe-RGB-Analyzer/)** · [Research group](https://github.com/LevineLab-Ariel) · [Report an issue](https://github.com/LevineLab-Ariel/Smart-Fe-RGB-Analyzer/issues)

## Application preview

<p align="center">
  <img src="assets/fe-measurement.png" width="320" alt="Mobile analyzer displaying a synthetic test image and its RGB measurements">
  <img src="assets/fe-results.png" width="320" alt="Mobile analyzer showing the synthetic concentration and recovery results">
</p>

*Mobile screenshots from the analyzer using the synthetic test image below.*

## Features

- Extraction of mean RGB values and standard deviations from a selected region of interest (ROI).
- Selection of Average RGB, R, G, B, or luminance as the analytical signal.
- Linear calibration using an existing equation or measured standards.
- Replicate measurements and statistical analysis, including SD and RSD.
- Direct recovery calculations using a reference concentration.
- Data export in Excel or TSV format.

## How to use

1. Open the analyzer in a web browser.
2. Select the analytical signal and activate the appropriate calibration equation, or fit a linear model using measured standards.
3. Upload an image and pan or zoom until the sensing spot is centered within the ROI.
4. Select **Capture** for each replicate measurement.
5. Enter the reference concentration, if applicable, and select **Store** to save the measurement group.
6. Copy or download the analytical report.

## Try the synthetic example

Download the original [demo sample PNG](assets/demo-sample.png) using the download icon on its file page.

1. Leave **Average RGB** selected and choose **Activate** with the prefilled equation. The calibration status reads **Synthetic demo**.
2. Choose **Upload image**, open the demo PNG, then choose **Fit image**. Keep the 60 × 60 ROI completely inside the center disk.
3. Enter `5.00` in **Reference C** and choose **Capture**. Choose **Store** to save the result.

| Measurement | Expected result |
| --- | --- |
| Mean R, G, B | 40, 70, 115 |
| Average RGB | 75.00 |
| Estimated concentration | 5.000 mM |
| Recovery | 100.0% |

This digital simulation checks ROI sampling and arithmetic.

## Measurement settings

| Parameter | Default setting |
| --- | --- |
| Analytical signal | Average RGB |
| Signal calculation | Y = (R + G + B) / 3 |
| Region of interest | 60 × 60 displayed pixels |
| Synthetic calibration equation | Y = −5.0000 × C + 100.000 |
| Calibration range | 0–10 mM |
| R² (optional) | Blank |

The prefilled equation uses synthetic coefficients for demonstration. To reproduce results from a study, enter the calibration equation reported in that paper and match its analytical signal, concentration units, working range, and imaging conditions. For a new experiment, enter a validated equation or fit your own measured standards.

For a linear equation `Y = kC + b`, the analyzer estimates concentration as `C = (Y − b) / k`.

## Recovery calculation

Direct recovery is calculated using the mean estimated concentration and the reference concentration.

`Recovery (%) = (C_measured / C_reference) × 100`

## Image measurement and reproducibility

The analyzer measures a 60 × 60 pixel region on the displayed browser canvas. Zooming changes the area sampled in the original photograph.

Consistent imaging conditions, browser settings, magnification, and ROI placement should be maintained for standards and samples.

## Research application

The analyzer supports research and semi-quantitative screening of paper-based Fe(III) sensors using a calibration appropriate to the sensor, sample matrix, and imaging setup.

## Software dependencies

The analyzer is implemented using HTML, CSS, and JavaScript
and runs directly in a modern web browser.

Excel export is supported by
[SheetJS Community Edition](https://sheetjs.com/) (version 0.20.3),
loaded from the official SheetJS CDN.

If the Excel library is unavailable, the report can be
exported in TSV format.

## Related software

[LevineLab RGB Analyzer](https://github.com/LevineLab-Ariel/LevineLab-RGB-Analyzer) supports original-image-pixel measurements and blank-corrected spike recovery calculations.

## Credits

Developed by **Jiawei Liu** in the Levine Research Group, Department of Chemical Sciences, Ariel University, Israel.
