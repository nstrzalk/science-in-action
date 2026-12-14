# Science in Action — Eratosthenes v2.1 | Development and QA

## Scope and changes

This is a targeted revision of the supplied v2.0 review ZIP, not a replacement project. The completed Instructor Guide (9) was inspected for the three measurement baselines, solar geometry and historical assumptions. The seven original HTML filenames, icons, logo and deployment path are retained.

| Exploration | Change |
|---|---|
| Where Is the Sun? | Retained the existing geometry and controls; shared responsive polish. |
| Geometry of Shadows | Two prominent prediction/inference buttons, mode-specific equation, calculated quantity and controls. Existing fixed geometry and preset retained. |
| Earth and the Sun | Named tropics/equator and reference angles on the annual graph; selected-date marker; same retained seasonal model. |
| When Is Solar Noon? | Fixed-scale Calgary shadow drawing, explicit overflow and no finite shadow at/below horizon, two-city solar-time readings and magnified longitude comparison. Existing daily solar elevation equation retained. |
| Measuring a Planet | Interactive geographical coordinate diagram and fixed-scale result comparison for historical assumptions; historical model source link; single-location correction shown only when relevant. |
| How Sure Are We? | Narrow view has a labelled nonzero vertical minimum and expands to include selected point; wide view highlights nominal narrow interval; fixed shared ±100% comparison scale and explicit ±10% zoom with overflow arrows; optional two-angle error exercise. |
| Accuracy and Precision | Plain-language variability control, mean/reference/range, retained samples on size changes, new-experiment versus add/reset behaviour. High-overlap observations use labelled 400 km bin counts rather than hiding observations; fixed horizontal domain. Changing bias or variability starts a new experiment. |
| Combined index | Shared course title and question, responsive tab buttons, standalone links, persistent frames with ResizeObserver/postMessage content sizing, fixed-height fallback. |

## Numerical checks

See NUMERICAL-CHECKS.txt. Historical reference is the model sphere, not an independent estimate. The single-location nominal calculation is 39,998.43 km before rounding (approximately 40,000 km). The angle inferred from 12.6 cm / 100 cm is 7.1814°, rounded to 7.2° to match the guide. Rounded historical coordinates give Syene zenith 0.35°, not exactly zero. Model-derived distances remain labelled. No claim is made about actual ancient errors.

## Testing performed

- Independently checked the numerical examples and the limits of the fixed percentage-change scale. All 15 inline JavaScript blocks in the eight HTML files passed Node syntax checks.
- Chromium, automated with Playwright: loaded the actual standalone HTML strings into the rendered page using set_content, exercised slider extremes, checked key buttons and calculations, and checked all seven modules at 1280, 768 and 390 CSS-pixel widths for document overflow. Examined desktop and phone screenshots. See BROWSER-CHECKS.txt for the 123 passing assertions, including sample preservation and high-bias repeated measurement, polar night, sunrise shadow clipping, and four historical reconstructions.
- Tested the combined index with its actual standalone HTML inserted into test-only srcdoc frames. All seven tabs rendered at all three widths, content height followed the active frame (within 35 px), and tab state persisted. No uncaught page JavaScript errors in these automated checks.
- Checked local relative markup asset paths and manifest icon paths. The three PNG assets are byte-identical to the supplied v2.0 ZIP. No required external script, stylesheet, library, network API or data source was added.

## Remaining acceptance checks / limitations

Direct file:// and URL navigation were blocked by the browser environment. The rendered-content tests therefore did NOT verify production iframe src navigation, actual GitHub hosting, relative-resource loading in a deployed browser, real mobile hardware, Safari/Firefox, complete keyboard traversal or add-to-home-screen installation. Offline operation of the extracted local HTML is supported by design, but opening actual file:// paths was not testable here. Hosted offline caching is not guaranteed (no service worker). Test the published site and a phone after deployment, including opening scientific notes and switching modes while embedded. No changes were made to the Instructor Guide or the original ZIP; no GitHub deployment was performed.

The simplified astronomy uses fixed representative seasonal dates, constant declination over the day, a spherical Earth and no refraction. The shadow diagram represents length in the vertical plane toward the Sun, not compass direction. Extremely small positive elevations are treated as at the horizon for numerical stability.
