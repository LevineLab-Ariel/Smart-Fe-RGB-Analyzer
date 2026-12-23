# Smart Fe-RGB Analyzer

A browser-based tool for estimating Fe(III)-equivalent concentrations from RGB measurements of fluorescent paper strips using a linear calibration model.

**[Open the analyzer](https://levinelab-ariel.github.io/Smart-Fe-RGB-Analyzer/)** · [Research group](https://github.com/LevineLab-Ariel) · [Report an issue](https://github.com/LevineLab-Ariel/Smart-Fe-RGB-Analyzer/issues)

## Application preview

<p align="center">
  <img src="assets/fe-measurement.png" width="320" alt="Smartphone-based RGB measurement of fluorescent paper strips">
  <img src="assets/fe-results.png" width="320" alt="Concentration estimation and recovery analysis">
</p>

*Representative smartphone screenshots showing RGB extraction and quantitative analysis of fluorescent paper strips.*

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

## Measurement settings

| Parameter | Default setting |
| --- | --- |
| Analytical signal | Average RGB |
| Signal calculation | Y = (R + G + B) / 3 |
| Region of interest | 60 × 60 displayed pixels |
| Calibration equation | Y = −4.2120 × C + 82.561 |
| Calibration range | 0–10 mM |

The prefilled calibration equation corresponds to the Fe(III)
calibration for compound 2-loaded paper strips under the
experimental conditions of the associated study.

For compound 1-loaded paper strips or matrix-matched
measurements, the appropriate calibration equation should
be entered before analysis.

Users should verify the analytical signal, calibration equation,
concentration units, and working range for their specific
experimental conditions.

## Recovery calculation

Direct recovery is calculated using the mean estimated concentration and the reference concentration.

`Recovery (%) = (C_measured / C_reference) × 100`

## Image measurement and reproducibility

The analyzer measures a 60 × 60 pixel region on the displayed browser canvas. Zooming changes the area sampled in the original photograph.

Consistent imaging conditions, browser settings, magnification, and ROI placement should be maintained for standards and samples.

## Research application

The Smart Fe-RGB Analyzer was developed for the analysis
of fluorescent paper strips containing aminopenicillin-derived
pyrazinone fluorophores.

Its applications include the estimation of Fe(III)-equivalent
concentrations in diluted commercial ferric chloride etchant
and synthetic acid mine drainage samples using appropriate
calibration equations.

The analyzer is intended for research and semi-quantitative
screening applications.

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
