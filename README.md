# North Sound coastal field guide

A responsive, static field journal with original coastal illustrations and three expandable field notes. The submitted page is [index.html](index.html).

## Mobile audit evidence

Google Lighthouse 13.9.1 ran in navigation mode against both versions on the same local HTTP server, using Chrome, simulated mobile throttling and a 412 × 823 CSS-pixel viewport at device scale factor 1.75.

| Measurement | Baseline | Final |
| --- | ---: | ---: |
| Performance | 96 | **100** |
| Accessibility | 65 | **100** |
| Best Practices | 96 | **100** |
| Largest Contentful Paint | 2.78 s | 1.50 s |
| Total transferred | 544 KiB | 187 KiB |
| Cumulative Layout Shift | 0 | 0 |

- Baseline [HTML report](evidence/baseline.report.html), [JSON results](evidence/baseline.report.json) and [audited source](evidence/before/index.html).
- Final [HTML report](evidence/final.report.html), [JSON results](evidence/final.report.json) and [390 px screenshot](evidence/mobile.png).

## Findings and changes

| Baseline finding | Implemented fix |
| --- | --- |
| Oversized PNG illustrations and late discovery of the largest image | Resized the artwork and exported JPEGs. Set high fetch priority on the hero image, supplied intrinsic dimensions and enabled native lazy loading on card images. |
| Render-blocking stylesheet | Inlined the small stylesheet in the document. |
| Missing viewport declaration and a desktop-only grid | Set the viewport to device width. At 740 px and below, the introduction, illustration and field cards stack in reading order. |
| Low-contrast labels, missing page language and missing image alternatives | Darkened label text, declared English, described the main illustration and marked decorative card images with empty alternative text. |
| Browser console error from a missing favicon | Declared an existing local image as the icon. The final console audit passed. |

The final report still estimates 98 KiB of potential image savings. The Python development server also serves uncompressed HTML and omits explicit asset cache lifetimes. The reported scores describe these local lab runs.

## Usability verification

Chrome checked widths of 320, 360, 390, 412, 740, 741, 768 and 1280 CSS pixels. At each width the test followed the field-index link, opened all three notes and compared the document scroll width with the viewport width. All widths matched with the notes expanded. [Recorded checks](evidence/layout-checks.json)

## Reproduce

From the repository root, start the server and open [the final page](http://127.0.0.1:8174/) or [the baseline](http://127.0.0.1:8174/evidence/before/).

~~~sh
python -m http.server 8174 --bind 127.0.0.1
~~~

With Chrome and Node.js installed, run the following in another terminal. Lighthouse uses mobile settings by default. Each command saves HTML and JSON reports.

~~~sh
npx --yes lighthouse@13.9.1 http://127.0.0.1:8174/evidence/before/ --only-categories=performance,accessibility,best-practices --chrome-flags="--headless" --output=html --output=json --output-path=baseline-rerun
npx --yes lighthouse@13.9.1 http://127.0.0.1:8174/ --only-categories=performance,accessibility,best-practices --chrome-flags="--headless" --output=html --output=json --output-path=final-rerun
~~~
