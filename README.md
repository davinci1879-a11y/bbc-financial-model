# Bareboat Financial Model

A single-page web tool for modelling bareboat charter (BBC) and sale-and-leaseback cash flows on a vessel. It runs entirely in the browser — no server, no build step.

船舶のベアボートチャーター（BBC）／セール＆リースバックのキャッシュフローを試算する、ブラウザだけで動く1ページのツールです。

## Open the tool

https://davinci1879-a11y.github.io/bbc-financial-model/

## Tabs

| Tab | What it shows |
|---|---|
| Parameters | All inputs: vessel price, charter terms, financing, FX, pre-delivery finance |
| Results | Cash flows, IRR and key outputs |
| Pre-Delivery | Pre-delivery instalments and financing |
| Sensitivity | Owner-side or charterer-side sensitivity tables |
| Amortisation | Loan amortisation schedule |
| Mkt Data Ref | Market data used as reference |

Inputs are entered on the Parameters tab only; the other tabs display results.

## Files

- `index.html` — the whole tool (HTML, CSS and JavaScript in one file)

## Notes

- The repository is public, so anyone can read the code. Keep deal-specific numbers in scenario files, not in the code.
- The page can be installed as an app if `manifest.json`, `service-worker.js` and the `icons/` folder are added; without them it works normally in the browser.
