# Homepage verification

The static homepage was rendered with JavaScript disabled at 390, 810, 1200, 1440, 1920, and 2560 CSS pixels wide and compared with the captured source homepage screenshots at those widths.

## Results

| Width | Pixel difference | Pixel agreement* |
| ---: | ---: | ---: |
| 390 | 49.22% | 50.78% |
| 810 | 47.38% | 52.62% |
| 1200 | 41.84% | 58.16% |
| 1440 | 40.81% | 59.19% |
| 1920 | 38.13% | 61.87% |
| 2560 | 43.57% | 56.43% |

*Pixel agreement is 100% minus the raw pixel difference reported by `pixelmatch`, including differences in page height. Across these six captures it averages about **56.5%**. This is a strict screenshot metric, not a perceptual score: video frame, text antialiasing, and section positioning all affect it. Treat it as a measured current result, not a claim that every detail matches.

Compressed JPEG screenshots are in `verification-screenshots/`; `results.json` contains the measurements and interaction checks. Pixel differences were calculated from the original PNG captures before JPEG compression. Every image element loaded, the local PP Editorial, GT Ultra, and Inter font faces were available, and the output has no scripts, frameworks, or iframes. At the largest viewport, Chromium reports an aborted request for the mobile hero video while switching to the desktop video source; the desktop video renders.

The following native interactions worked with JavaScript disabled:

- Open the mobile navigation disclosure.
- Follow the `Where We Go` in-page link.
- Select another testimonial using its radio control.
- Reject malformed newsletter email and accept a well-formed address through native validation.

## Limits

The inquiry and newsletter controls do not transmit submissions because the captured site relies on a hosted Framer runtime and no static submission endpoint was available. No sending behavior is simulated. Animated behavior that depended on the original site's JavaScript is represented with CSS/native browser behavior; the video hero, hover states, scrolling tracks, and reduced-motion preference are supported.
