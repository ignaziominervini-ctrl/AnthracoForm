# AnthracoForm – Saharo-Sindian (Sindh)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20487673.svg)](https://doi.org/10.5281/zenodo.20487673)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**A single-file, offline tool for anthracological determination and analysis —
Saharo-Sindian regional module (reference collection: Sindh, Indus Valley).**

AnthracoForm is a self-contained HTML application for recording, managing and
analysing wood-charcoal (anthracological) data. It runs entirely in the browser
with no installation and no internet connection required, and stores data in a
CSV format designed to be analysis-ready in R.

AnthracoForm has two regional modules, Saharo-Sindian (Sindh) and Eastern
Mediterranean (Lebanon), that run the same code:
their files differ only in the REGIONAL MODULE DATA block at the top of the HTML
(reference database, taxa dictionary and ecological categories, dichotomous key,
sources). This module is configured for the eastern part of the Saharo-Sindian
floristic region (Indus plain and Thar): dichotomous key and reference database
from Lancelotti (2018, Supplementary Material S2). The key reproduces the
published one couplet by couplet; the database holds 25 of its 27 taxa, without the
modern introductions *Prosopis juliflora* and *Leucaena leucocephala*. Ecological
categories: dry thorn scrubland, riverine, mountain forest and other.
Taxon names follow Plants of the World Online (POWO 2026): two names of the
published key are updated, *Clerodendrum phlomidis* (for *Rotheca multiflora*) and
*Senegalia ferruginea* (for *Vachellia ferruginea*); see the CHANGELOG.

Module names follow floristic regions (Loidi & Vynokurov 2024); the place in
brackets is where the reference collection was made. Until v1.2 this module was
called Sindh.

## Features

- Charcoal fragment data entry with IAWA anatomical feature coding: hardwood list
  (IAWA Committee 1989) for angiosperms, softwood list (IAWA Committee 2004) for
  gymnosperms; each feature is recorded as absent (0), present (1), required present (2, present and diagnostic),
  required absent (3, absent and diagnostic) or not assessed (empty), as in the p/a/r/e searches of InsideWood
- Taphonomic alterations (among them xylophagous activity and fungal hyphae) and morphology
  (twig, pith, bark, reaction wood, measurable ring curvature) recorded for each fragment
- **Quick analysis** (⚡ button in the header, or Alt+Q): a faster view of the form for those who identify the taxa without recording every IAWA feature; it hides the IAWA panels, the photos and the observed sections. Only the view changes: the CSV is the same, and quick and complete records can be mixed in a file
- Help mode for new users: an explanation appears when the mouse rests on any element
  (can be switched off)
- Taxon determination with a customisable taxa dictionary (auto-fill of family and
  ecology; both set to undetermined for undetermined fragments)
- Required fields, set by the protocol (in the AnthracoForm protocol: sample, site, SU, wood type, channel, fraction, fracture type, family, eco): an
  empty one turns red and the record is not saved; records of older files show their empty
  required fields in red when opened
- IAWA reverse lookup, dichotomous key and taxon comparison against the reference
  database of the module; the comparison also offers the morphological types of the open file
- Automatic saturation (taxon accumulation) curves per stratigraphic unit (SU), or per SU
  and context when the context is filled in, as in
  Kabukcu & Chabal (2021), counting the rank that is certain: *Genus* cf. *species* counts as
  *Genus* sp., while indeterminate, cf. *Genus* and "/" determinations stay out of the curves
- Morphological types (type_1 … type_20) for woods recognised but not yet named: on a
  genus-level determination they count as taxa of their own in the curves, and they are
  resolved in one step when identified
- Saturation panel in the form: the curve of the current fragment drawn up to the next step,
  with taxa and fragments on the HF+LF and DS curves of the SU and on the HC curve of the site
  (steps of the protocol; 100, 200, 250, 300 and 400 fragments in the AnthracoForm protocol) and the flat stretch at the end of the curve
  (50 fragments without new taxa in the AnthracoForm protocol)
- SU summary and whole-assemblage views, including the ecological composition
- Quick record lookup by SU or id_det, for editing existing records
- Photographs of the fragments linked from a folder chosen once (📷 *Charcoal photos*), wherever it is (several per section; Chrome, Edge);
  those whose name has section and fragment (`…_TRV_ID032_1.jpg`) are found by themselves
- Reference collection photos read from a folder chosen once (🖼 *Ref photos*), wherever it is: one file per photo named
  `Genus_species_TRV_01.jpg`, `…_TAN_01.jpg`, `…_RAD_01.jpg`): shown in the taxon comparison, beside the determination, in the
  reverse lookup and at the end of the key; a viewer puts up to three taxa side by side, one section at a time, at 100% on a
  click. The folder is only read (Chrome, Edge)
- Photos of the site fragments, from the records of all the sites, in the same places as the reference photos: always marked
  (*COLLECTION*, or site and number of the fragment), collection first; with one taxon the viewer puts the two side by side
- **Start screen**: data (new or existing CSV), protocol and photo folders, then the form
- **Editable protocol** (⚙ *Protocol*): the AnthracoForm protocol of the laboratory (S3) is the default; up to three
  custom protocols set the sieves (and so the fractions), the channels in use, the steps of the curves, the flat stretch
  and the required fields. Every record stores the protocol it was made with (column `protocol`); opening a file brings
  its protocols back, and a window warns if the file was saved with a protocol other than the one in use. The reports
  give the protocols of their records, with a summary and the references
- Accessibility (button *Aa*): four visions (standard, sunlight, low vision, colour-blind) and four themes of colours and
  font, the same as in FLOAT and shared with it; every text at least 4.5:1 on its background
- A4 PDF reports of one record, of a taxon or of a morphological type, with all their photographs, and of the whole assemblage (composition, taxa, ubiquity, taxa × SU, diversity indices, discovery curves, taphonomy, photo atlas);
  export of publication-ready figures (B&W, 170 mm, 300 DPI)
- CSV import/export compatible with R workflows

## Usage

Open `AnthracoForm_Saharo-Sindian.html` in a modern browser (Chrome or Edge recommended,
for File System Access API support: the CSV file is written directly at each
save). No server, no dependencies, no internet connection
needed. In browsers without file access, open an existing file with Open CSV and save
it with Download CSV.

To try it without data of your own, the folder [`demo/`](../demo) has three invented sites and real
photographs of *Tamarix aphylla* (reference collection and one archaeological fragment); its README says what to do.

## How to cite

If you use AnthracoForm in your research, please cite it as:

> Minervini, I. (2026). *AnthracoForm: Offline single-file tool for anthracological
> determination and analysis* (v1.15.1). Zenodo.
> https://doi.org/10.5281/zenodo.20487673

## Authors

Ignazio Minervini, CASEs Research Group (Culture, Archaeology and Socio-Ecological
Dynamics), Universitat Pompeu Fabra, Barcelona.

## AI Acknowledgement

AnthracoForm was developed with the assistance of Claude (Anthropic), an AI
assistant used throughout the design, coding, and testing of the tool. The
authors acknowledge the role of AI-assisted development in this work, in the
spirit of transparency encouraged by the scientific community.

## License

Released under the MIT License. See the [LICENSE](LICENSE) file for details.

The PDF record sheet uses html2canvas 1.4.1 (© Niklas von Hertzen) and jsPDF 2.5.1
(© James Hall, yWorks GmbH and contributors), both released under the MIT License
and embedded in the HTML file, so the tool never needs the internet.

## References

- IAWA Committee (1989). IAWA list of microscopic features for hardwood
  identification. Wheeler, E.A., Baas, P., and Gasson, P.E. (eds.).
  *IAWA Bulletin*, 10(3), 219–332.

- IAWA Committee (2004). IAWA list of microscopic features for softwood
  identification. Richter, H.G., Grosser, D., Heinz, I., and Gasson, P.E. (eds.).
  *IAWA Journal*, 25(1), 1–70.

- Kabukcu, C., and Chabal, L. (2021). Sampling and quantitative analysis methods in
  anthracology from archaeological contexts: achievements and prospects. *Quaternary
  International*, 593–594, 6–18. https://doi.org/10.1016/j.quaint.2020.11.004

- Lancelotti, C. (2018). 'Not all that burns is wood'. A social perspective on
  fuel exploitation and use during the Indus urban period (2600–1900 BC).
  *PLOS ONE*, 13(3), 1–23.

- Loidi, J., and Vynokurov, D. (2024). The biogeographical kingdoms and regions of
  the world. *Mediterranean Botany*, 45(2), e92333.
  https://doi.org/10.5209/mbot.92333

- POWO (2026). *Plants of the World Online*. Royal Botanic Gardens, Kew.
  https://powo.science.kew.org/ (accessed 19–20 October 2026).
