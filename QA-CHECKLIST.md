# QA CHECKLIST

## Asset integrity
- [x] 13 original slide images included unchanged.
- [x] 26 original transparent part PNGs included unchanged.
- [x] 59 in-slide image/diagram interaction crops included.
- [x] 26 text-reveal crops included.

## In-slide behavior
- [x] Descriptive text is hidden initially at its original location.
- [x] Plus control reveals the original text crop in that exact location.
- [x] Minus control hides the text again.
- [x] No external explanation panel, sidebar, popup card, or floating toolbar.
- [x] Existing image/diagram hotspots remain inside the original artboard.
- [x] 26 transparent parts remain in the slide 09 assembly sequence.

## Technical checks
- [x] JavaScript syntax check (`node --check`) passed after the reveal update.
- [x] Reveal crop references are generated from the source slide assets.
- [x] Reveal zones are bounded within the 16:9 artboard.
- [ ] Full interactive browser QA not completed in this environment.
- [ ] Exact 3D/CAD assembly alignment is not certified; the supplied references do not include measured part-placement coordinates.
