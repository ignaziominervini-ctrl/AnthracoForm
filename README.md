# AnthracoForm

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20487673.svg)](https://doi.org/10.5281/zenodo.20487673)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Offline, single-file tools for anthracological determination and analysis.**

No installation, no server: each version is one HTML file that runs in any web browser
(Chrome or Edge recommended: they save directly to the CSV file) and stores data as R-ready CSV.

Meant for students and professionals alike: a switchable Help mode explains every field, IAWA features
are recorded as present, absent, required present or required absent (0–3, as the p/a/r/e
codes of InsideWood), saturation curves are drawn while you record, and PDF reports collect a record,
a taxon or a morphological type with all their photographs.

The protocol of our laboratory is the default, but it is not imposed: up to three custom protocols set the sieves,
the channels in use, the steps of the curves, the stop rule and the required fields, and every record stores the
protocol it was made with.

## Regional versions

| Version | Folder | Reference taxa | Status |
|---|---|---|---|
| Saharo-Sindian (Sindh) | [`Saharo-Sindian/`](Saharo-Sindian) | Indus plain and Thar, angiosperms, 25 taxa | v1.15.1 |
| Eastern Mediterranean (Lebanon) | [`Eastern-Mediterranean/`](Eastern-Mediterranean) | gymnosperms + angiosperms, 93 taxa | v0.16.1 (pre-release) |

Module names follow floristic regions (Loidi & Vynokurov 2024, *Mediterranean Botany*
45(2): e92333); the place in brackets is where the reference collection was made.
Until v1.2 the modules were called Sindh and Lebanon.

Each folder contains the HTML file, its own README, CHANGELOG and LICENSE.
Documentation (data dictionary, user guide and a short version of our laboratory protocol) is in [`docs/`](docs).

## Try it

[`demo/`](demo) is a folder with three invented sites and real photographs of *Tamarix aphylla* (a specimen of the
reference collection and one archaeological fragment). Open the HTML file that is in it and follow its README: it shows
the start screen, the photographs recognised by their names, the photo viewer with the reference collection
beside the fragment, and the window that warns when a file was saved with another protocol.

## Related

AnthracoForm can also be used inside FLOAT (*Field and Laboratory Offline Archaeobotany Toolkit*, https://doi.org/10.5281/zenodo.25396233),
an offline workflow for archaeobotanical data from the sample to the map. The copy distributed with FLOAT adds a map of
the taxon, read from the database of sites that FLOAT writes, and the data folder of the project.

## How to cite

Cite the specific version you used; see the README in each folder.
The Zenodo concept DOI above always resolves to the latest archived release.

## Authors

Ignazio Minervini, CASEs Research Group (Culture, Archaeology and Socio-Ecological
Dynamics), Universitat Pompeu Fabra, Barcelona.

## License

MIT. See [LICENSE](LICENSE).
