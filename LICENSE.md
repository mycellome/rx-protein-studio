# Licence

This repository holds the page of [Protein Studio](https://mycellome.github.io/rx-protein-studio/), a zoomable view of
a protein along its sequence. © 2026 Xiaopeng Zhu, except for the third-party material below.

## What is ours

- **Code** — the page (`index.html`, `favicon.svg`) and its bundle (`dist/bundle.js`): the MIT License, below.
  Third-party code bundled in it keeps its own licence.

## What is not ours

None of it is stored in this repository: the page fetches it from its source when a reader opens a protein, and it
keeps its own terms; our licence does not cover it.

- **Protein entries** — sequences, features, variants and their descriptions: [UniProt](https://www.uniprot.org/)
  (the UniProt Consortium), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Predicted structures' confidence (pLDDT)** — the [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/)
  (Google DeepMind and EMBL-EBI), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); its use is subject to
  [EMBL-EBI's terms of use](https://www.ebi.ac.uk/about/terms-of-use).
- **Predicted effects of substitutions** — AlphaMissense (Google DeepMind), as served by the AlphaFold Protein Structure
  Database, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

AlphaFold's confidence and AlphaMissense's scores are predictions: not validated for, nor approved for, clinical use.

## MIT License

Copyright (c) 2026 Xiaopeng Zhu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
