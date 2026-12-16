# ThermoFM manual assistant: online demo

KU RIG-2026 ThermoFM, Task 3.1 research prototype. Open the live page from this repository's GitHub Pages link.

- **Questions:** 53 test questions. The answers were prepared in advance by the full assistant, which runs on a laptop with a local AI model. Each quote is marked yellow on the cited manual page.
- **Heat map check:** runs live in your browser with Pyodide (Python in the browser). No AI model; pictures stay on your device. It may give a slightly different number of spots from the laptop app on some pictures.
- **Manual pages** in `pages/` are extracts of FAA and NASA documents (US Government works).
- **Pictures** in `examples/`: sources and licences in `CREDITS.md`.

## Backend of the full assistant

- **Manual Q&A:** RAG with hybrid search (BM25 + `nomic-embed-text` embeddings) and **Qwen3 4B Instruct**, zero-shot, running locally. Every quote is checked against the manual text before it is shown.
- **Heat map check:** classical image processing (multi-scale blob detection), no AI model.
- **Photo check:** **Qwen3-VL 4B Instruct**, zero-shot.
- **Planned:** a U-Net trained on open CFRP thermography data (https://doi.org/10.5281/zenodo.5426793) to replace the heat map rules if it scores better, then tests on other CFRP and GFRP plates.

Research prototype only. Always read the cited manual page before acting.
