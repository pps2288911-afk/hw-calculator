# HW Calculator

**Estimated Wind Calculator for Helicity 1.8.4.1**

HW Calculator is a community-made, browser-based tool for interpreting wind readings recorded during Helicity gameplay. It compares DOW 6 scan readings and probe readings, then presents contextual estimates for the tornado's steady circulation and possible sub-vortex peaks.

## What it does

- Accepts a maximum observed wind reading in mph.
- For DOW 6 scans, uses the scan distance in Roblox studs and the reading position to contextualize the result.
- For probe readings, uses the recorded maximum and the selected position (right side, eye, left side, or unknown) to produce a contextual range.
- Shows the entered reading alongside separate steady-wind and theoretical sub-vortex ranges.
- Adds a small scan-to-scan variation to DOW estimates so repeated readings can differ slightly.
- Saves calculation history in the current browser and lets the player clear it.
- Provides an interface translation control and rotates through Helicity-inspired background scenes.

## How to use

1. Open `index.html` in a modern browser.
2. Open the **Calculator** tab and choose **DOW 6 Scan** or **Probe Winds**.
3. Enter the maximum mph reading and select where it was recorded.
4. For DOW 6, also enter the scan distance in studs.
5. Calculate the estimate and review the result and saved history.

## How to read the result

For DOW 6, the constant-wind value remains the mph entered from the scan. The theoretical range applies contextual adjustments based on distance, scan position, and a small simulated scan variation; its upper range can include possible sub-vortex peaks. For probes, the selected position changes how much additional range is applied. The right side is treated as the stronger probe sector, while readings near the eye or left side may be lower.

The distance and position values are gameplay context, not physical measurements. A scan that is very close to or far from the tornado can be less representative. The estimate is intentionally a range because a DOW scan may not resolve small sub-vortices and a probe may miss the tornado's strongest point.

## Limitations

This is an unofficial gameplay aid. It does not access Helicity servers, read game data, or reproduce a verified in-game formula. It does not measure real weather and must not be used for real-world forecasting, warnings, or safety decisions. Results depend on the values and position supplied by the player and should be treated as illustrative estimates, not confirmed tornado wind speeds.

## Privacy and data

The site has no account or sign-in system. Calculation history and the translation cache are kept in the browser's `localStorage` on the current device. The optional translation feature sends interface text to Google Translate's public translation endpoint; the calculation itself runs in the browser and does not require an API key.

## Run locally

All files are static. Keep the images and folders in their existing relative locations, then open `index.html` or serve the `outputs` folder with any static web host.

## Publish with GitHub Pages

After adding these files to a GitHub repository, open **Settings → Pages**, choose **Deploy from a branch**, select the default branch and the repository root, and save. GitHub Pages will provide a public URL after the deployment completes.

## Project files

- `index.html` — interface, calculator, translation, and browser-side history.
- `helicity-logo.png` — the HW Calculator logo.
- `helicity-background.png` and `backgrounds/` — site background artwork.

