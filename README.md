# Protein Studio

Any protein in UniProt along its sequence: residues across, tracks down, zoomable from the whole chain to single
residues. Domains, regions, sites, modifications and natural variants from UniProt; AlphaFold's per-residue confidence
(pLDDT); AlphaMissense's predicted effect of every possible substitution; hydropathy from the sequence.

Live: https://mycellome.github.io/rx-protein-studio/

- **Open a protein** by its UniProt accession (`P04637`), entry name (`P53_HUMAN`) or gene (`TP53`: a human one first).
  The same box goes to residues in the protein shown: `100-200`, `R175`, `R175H`.
- **Zoom** with the wheel, a pinch (a trackpad or two fingers on a touch screen), the toolbar's − / + / Whole (the keys
  − + 0) or a double-click (Shift + double-click zooms out); drag to pan. Letters appear from about 9 px a residue.
- **Click a feature** for its card. A variant's card has AlphaFold's confidence at that residue and AlphaMissense's score
  for that substitution. Double-click a feature to zoom to it.
- **The address keeps the view**: `?id=P04637#120-160` opens TP53 at residues 120–160. **SVG** saves the view as a figure.
- **Its DNA**: the protein's card opens the NCBI record that codes it (for a human gene, its MANE Select transcript)
  in [Sequence Studio](https://mycellome.github.io/rx-sequence-studio/); a variant's card opens its codon there.

Nothing is installed and nothing is stored: the page asks UniProt's REST API and the AlphaFold Protein Structure
Database directly from the browser, for the protein you open.

## How it is made

The page (`index.html`, `favicon.svg`) and its bundle (`dist/bundle.js`) are built from rx-protein-studio, a protein
app on the rx axis engine (the same engine as Genome Studio's browser):

```sh
npm run site                                   # → site/: a production build, this README and LICENSE.md
rx publish site --to github:mycellome/rx-protein-studio --yes
```

## Data and licences

The data is fetched when you open a protein, not stored here:
[UniProt](https://www.uniprot.org/) (CC BY 4.0) and the [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/)
with its AlphaMissense predictions (Google DeepMind and EMBL-EBI; CC BY 4.0, under
[EMBL-EBI's terms of use](https://www.ebi.ac.uk/about/terms-of-use)). AlphaFold's confidence and AlphaMissense's scores
are predictions, not validated for clinical use. See [LICENSE.md](LICENSE.md).
