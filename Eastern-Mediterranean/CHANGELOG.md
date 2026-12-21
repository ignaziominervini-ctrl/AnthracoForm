# Changelog

All notable changes to AnthracoForm – Eastern Mediterranean (Lebanon), formerly Lebanon, are documented here.
This project follows simple incremental versioning; v0.x are pre-release builds,
to be promoted to v1.0 once validated on real assemblages.

## [v0.16.1] - 2026-12-21

### Changed
- The tabs of the custom protocols always read *Custom 1*, *Custom 2*, *Custom 3*, in the window of the protocols and on the start screen. The name of a protocol is written in the window and appears as a tooltip on its tab. Before, a tab showed the name, and two places with the same name (for instance after opening a file saved with another version of a protocol of that name) read *Name (1)*, *Name (2)*

### Notes
- Nothing else changes: CSV schema v1.8 (225 columns); a file saved by v0.16.1 is identical, byte for byte, to one saved by v0.16. User guide S2 v1.15.1: section 3.7 and its figure

## [v0.16] - 2026-12-21

### Added
- **Start screen**, at every start: *1 Data* (New CSV, Open CSV), *2 Protocol*, *3 Photos* (optional), then *Open the form*. The data come first because a file brings its own protocol. Under each step the screen shows where things stand (file and records, summary of the protocol, folders ✓). The welcome message is part of it and can be hidden for good (×); a click on the title *AnthracoForm* brings the screen back
- **Editable protocol** (⚙ *Protocol*). The AnthracoForm protocol (the protocol of the laboratory, S3) is the default and cannot be changed. Beside it, up to three custom protocols (*Custom 1–3*), each with a name, a reference, the sieves (the fractions are built from them: 6 5 4 3 → >6, 6–5, 5–4, 4–3, stored as `gt6`, `6to5`…), the channels in use, the steps of the saturation curves, the flat stretch that closes a curve and the required fields (site and SU always are). Every valid change is applied to the form at once and kept in the browser; a wrong value is not applied, and the window says why
- **Column `protocol`**, last in the CSV: every record is saved with the protocol in use, `AnthracoForm protocol` or the whole definition of a custom one, readable (`Lab X | sieves 6/5/4/3 | channels HF/LF/HC | steps 50/100 | flat 100 | required site_code/su/… | ref …`). A record already saved keeps its own protocol when the one in use changes
- **The protocol of the file at opening**: the custom protocols saved in a file come back into the three places, on any computer. If the file was saved with a protocol other than the one in use (its last record), a window shows the two side by side and asks which one to use; records without a protocol can be marked with the chosen one (the file is then saved). If the three places are taken, the window says that the protocol of the file could not be loaded
- **Stop rule beside the curves**: the panel and the curve windows show the flat stretch at the end of each curve (`flat 23/50`) and *stop rule met* when it is reached. The form never stops the recording: the decision stays with the analyst
- **Protocol in the reports**: the assemblage report names on its first page the protocols of its records, and on its last page gives each of them with its parameters, its number of records and its references; the record sheet names the protocol of the record

### Changed
- File bar: *New CSV*, *Open CSV*, 🖼 *Ref photos* (reference collection), 📷 *Charcoal photos* (photographs of the fragments), ⚙ *Protocol*. The photo buttons keep their names; ✓ says that the folder is connected, and its name is in the tooltip
- The buttons of the fractions and of the channels, the stop rule and the required fields follow the protocol in use; a fraction or a channel of a record that is not in the protocol in use is shown dashed
- The welcome window is now part of the start screen; *don't show again* is gone

### Removed
- **Data folder** (📁) and the menu of the sites. With them went the sample of the record read from `SITE_samplings.csv`, the opening of a site from FLOAT (`…html#site=`) and the photos in `SITE/photos`; the photos come from 📷 and 🖼. They stay in the copy of AnthracoForm distributed with FLOAT

### Notes
- CSV schema v1.8: 225 columns, `protocol` added last. Files of the schema v1.7 open as before; their records have an empty `protocol` until they are saved again, or marked when the file is opened

### Documentation
- Data dictionary S1 v1.8 (column `protocol`). User guide S2 v1.15: start screen, file bar, protocol window, protocol of the file, stop rule, protocol in the reports; the data folder is no longer described. Protocol S3: what is editable in the form, and the stop rule shown beside the curves. Demo S4: the files of the three sites carry their protocol, DEMO3 a custom one

## [v0.15] - 2026-12-19

The first version published on its own since v0.9. It gathers the changes made from v0.10 to v0.14 in the copy of AnthracoForm
that is distributed with FLOAT (*Field and Laboratory Offline Archaeobotany Toolkit*, https://doi.org/10.5281/zenodo.25396233), listed below, without the map of the taxon.

### Added
- **Reference photos folder** (🖼 *Reference photos* in the file bar): the folder of the photographs of the reference collection can be connected on its own, wherever it is on the computer. It is chosen once and remembered by the browser, like the photo folder. It may be the folder that holds the photos (also in sub-folders, two levels), or one that holds `charcoals/Eastern-Mediterranean/` or `Eastern-Mediterranean/` (`Ref_collection`, `_REF`…): then the folder of the region of the module is read. Without it the collection is looked for inside the data folder, as before; when both are there, the connected folder is used. If the folder is renamed or moved, the button and a message say so
- **Photos of the fragments recognised by their name also in the photo folder** (📷): before, only in `<SITE>/photos` of the data folder. A CSV opened by hand, or a site without its own folder `photos`, now gets them from the 📷 photo folder (two levels of sub-folders). There a name that begins with a site code (`ABC_SU11_HC_TRV_ID032_1.jpg`) is only for the records of that site; the folder of the site is looked at first, and a photo found in both is listed once
- So the three things can be kept in three different places: the CSV file (*Open CSV*), the photos of the fragments (📷) and the reference photos (🖼). With a data folder that holds them all, nothing changes
- **Alt+click** on 📷, 🖼 or 📁 forgets that folder
- Help bubbles for 🖼 and for what is new in 📷 and 📁

### Changed
- The file bar goes to a second line when the window is narrow or the names of the folders are long, instead of squeezing the name of the file

### Removed
- **Map of the taxon** (🗺, v0.13): not in this version. It reads the tables of the database of sites written by FLOAT (`_DB_data`), so it stays in the copy of AnthracoForm distributed with FLOAT; a map that reads a plain table of coordinates is planned

### Notes
- CSV schema unchanged (v1.7, 224 columns): a file saved by this version is identical, byte for byte, to the one saved by v0.14
- A demo folder (`demo/`) with invented data and real photographs of *Tamarix aphylla*, of the reference collection and of one archaeological fragment, shows the photographs at work

### Documentation
- User guide S2 v1.14: data folder and site menu, sample of the record, vision and theme (*Aa*), the two photo folders, photos recognised by their name, reference photos and photo viewer. Protocol S3: hand-collected charcoal of Phase 0, up to 10 fragments per SU longer than 4 mm, completed with fragments longer than 2 mm. Data dictionary S1 unchanged (v1.7)

## [v0.14] - 2026-12-17

### Added
- **Photos recognised by their name**: a photo of the folder `<SITE>/photos/charcoals/` (or `<SITE>/photos/`) whose name says the section and the fragment, e.g. `ABC_SU11_HC_TRV_ID032_1.jpg` (TRV, fragment 32), is shown with its record, in *Compare Taxa*, in the viewer and in the reports, also when nobody has written it in the record. If the name has an SU, it must be that of the record. A photo put in the folder while its record is open appears when you come back to the window. These names are in italics and are written in the record the next time it is saved
- Photos of the folder that match no record (no section or no ID in the name, or an ID or SU that is not that of a record) are counted and named in *Compare Taxa*

### Notes
- CSV schema unchanged (v1.7, 224 columns). Opening and browsing the records writes nothing

## [v0.13] - 2026-12-17

### Added
- **Map of the taxon**, only in the copy distributed with FLOAT (not in the version published on its own: see v0.15) (🗺 beside *det*, with the number of sites; also on the cards of the *IAWA Reverse Lookup*): the sites where the taxon was found, nearer the stratigraphic units, and the points where it grows today. It reads the tables of the database in the data folder (`_DB_data`: 01_site, 03_su, 04_context, finds_site, finds_su, finds_context, curr_veg), the same that QGIS reads, and never writes them; without those tables the button is not there
  - *cf.* and the species are shown together (the list says which is which); *whole genus* adds the other species of the genus; finds without coordinates are counted and stay in the list
  - a click on a place shows its finds (type of remain, N, reference); *n SU* goes near the site; *Save PNG* saves the map
  - offline: base map Natural Earth (public domain) inside the file, no tiles, from the Mediterranean to the Bay of Bengal
- **Photos in the folder of the site**: the photos of the records are looked for in `<SITE>/photos/charcoals/` of the data folder first, then in `<SITE>/photos/` (`foto` and `fotos` are accepted), then in the 📷 photo folder. The record keeps the name inside that folder, also with sub-folders. With `photos` there is no second folder to connect, and the window to choose a photo opens there. Records with photos in the common folder work as before

### Notes
- CSV schema unchanged (v1.7, 224 columns): a file saved by this version is identical, byte for byte, to the one saved by the previous one

### Documentation
- User guide S2 is still v1.7: the map and the folder `photos` are not in it yet either

## [v0.12] - 2026-12-17

### Added
- **Reference collection photos** and **data folder renamed or moved** (already in the Saharo-Sindian module, v1.10): the photographs of the modern reference collection are read from `Ref_collection/charcoals/Eastern-Mediterranean/` in the data folder, one file per photo named `Genus_species_SEC_NN.jpg` with SEC = `TRV`, `TAN` or `RAD`. They appear in *Compare Taxa*, beside *det* (📷), in the reverse lookup, at the end of the key and in a viewer of the whole window (up to three taxa side by side, one section at a time, 100% on a click). The folder is only read. When the data folder is no longer where it was, the form takes the one that FLOAT remembers, or says *not found*
- **Photos of the site fragments beside those of the reference collection**: the photos written in the records (*photo_trv*, *photo_tan*, *photo_rad*) of the open file, and of the files of determinations of every site of the data folder, are shown in the same places as the reference photos (Compare Taxa, 📷 beside *det*, reverse lookup, key, viewer). They are read from the photo folder (📷) and go under the identification that the record has now: when a fragment is identified again, its photos move by themselves; nothing is copied or renamed
  - **always marked**: *COLLECTION* on a photo of the reference collection, site and number (e.g. *MGL 25*, with *cf.* when the identification has it) and a dashed frame on a fragment. A modern reference is certain, an identified fragment is an opinion: the two are never confused. In every list the collection comes first
  - *All / Collection / Site fragments* choose what is shown (remembered by the browser)
  - in the viewer, **one taxon** with both kinds of photos shows them side by side, collection on the left and site fragments on the right, also one section at a time and at 100%
  - **morphological types** of the open file can be compared by their photos, too
  - photos not shown are counted, with the reason: photo folder not connected, or file not found in it
- A folder of the region with one or two wrong letters in its name is found all the same

### Notes
- Determinations with "/" and undetermined fragments are not listed under a taxon
- CSV schema unchanged (v1.7, 224 columns): a file saved by this version is identical, byte for byte, to the one saved by the previous one

### Documentation
- User guide S2 is still v1.7: data folder, sample of the record, *Aa*, reference photos and photos of the site fragments are not in it yet

## [v0.11] - 2026-12-15

### Added
- **The sample of the record, from the samplings**: with the data folder connected, *id samp.* is looked up in `SITE_samplings.csv` of the site (the file of the samples written by FLOAT). Trench, SU and context of a new record are those of the sample, and so is the channel when the sample type says it (HC, STR, C14, DS; a flotation sample is HF or LF and is chosen by hand). A line under the fields says which sample it is (type, unit, litres, date) and warns when the number is not in the samplings; when the form says something else than the samplings, it says so and offers *use the samplings*. What is typed by hand in trench, SU or context stays; with KEEP on *id samp.* the next record already has the sample and its unit. A record already in the file is never changed by itself: opening and browsing write nothing. The samplings are read again when the window comes back, so a sample added in FLOAT in the meantime is found. Without a data folder (a CSV opened by hand) nothing changes. CSV schema unchanged (v1.7, 224 columns)
- **Vision and theme** (button *Aa* in the file bar), the same as in FLOAT: four visions (Standard; Sunlight, black on white with thicker lines and everything a little larger; Low vision, light on black, larger still, a legible font and a strong focus ring; Colour-blind, blue / ochre / crimson, with signs besides colour) and four themes of colours and font (Olive, Slate, Sand, Night). The choice is kept in the browser under the same keys as FLOAT, so the two forms look the same, and a change made in one arrives in the other at once. Reports, exported figures and charts keep their own colours: they are always on paper
- Help bubbles for *Aa* and for the sample of the record

### Changed
- **Contrast**: every text of the page reaches at least 4.5:1 on its background (3:1 for large text) in every vision and theme. The green and the secondary text of the usual theme (Olive) are a little darker; the colours of the three sections (TRV, TAN, RAD), of family names and of the couplets of the key, before written as fixed colours, now follow the theme; buttons on a coloured band have a plain ground. One exception, in the Standard vision only, is what is dimmed on purpose as before (the features of a section not yet observed, the D of a feature not marked diagnostic): in the other visions they keep their full contrast and the section has a dashed frame instead
- The text of a selected row (IAWA feature, row of the saturation panel, option of the report window) takes the colour of the selection
- The keyboard focus is always visible; figures are aligned in columns

### Documentation
- Data dictionary S1 unchanged (CSV schema v1.7). User guide S2 is still v1.7: the data folder (v1.8), the sample of the record and the button *Aa* are not in it yet

## [v0.10] - 2026-12-09

### Added
- **Data folder** (📁 in the file bar): the folder of the project, with one subfolder per site that holds the file of its determinations, `SITE_determinations.csv` (e.g. `MGL/MGL_determinations.csv`). It is chosen once and remembered by the browser, like the photo folder: it connects by itself when the permission is already granted, otherwise at the first click on the page. A **Site** menu next to it lists the site subfolders and opens the file of the chosen site; a site without the file gets a new one, after asking. New records take the site of the file in the *site* field; saving a record of another site into it asks first. When the file is opened, records of another site are reported
- **Opening on a site from a link**: the address `…html#site=MGL` opens `MGL/MGL_determinations.csv` of the data folder by itself (a missing file is created with the header); changing the address while the form is open switches file, after asking if the form has unsaved changes. The DETERMINATIONS links of FLOAT use it. If the data folder was already chosen in FLOAT in the same browser, AnthracoForm uses it without asking again
- Help bubbles for the data folder and the site menu

### Changed
- **Saving keeps the format of the open CSV**: separator (`;` of Excel or `,`) and BOM are the ones of the file. Before, every save rewrote the file with `,` and without BOM, so a CSV kept with `;` for Excel changed format at the first save. New files are written with `,` and without BOM, as before. CSV schema unchanged (v1.7, 224 columns)

### Fixed
- The time of the last save shown in the file bar is cleared when another file of the data folder is opened (it showed the save of the previous file)

## [v0.9] - 2026-12-03

### Added
- **Required fields**: id_samp, site, SU, wood type, channel, fraction, fracture type, family and eco. When a record is saved with one of them empty, the empty boxes turn red and the record is not saved until they are filled (no message: only the red boxes). When an existing record is opened, its empty required fields are shown in red as well, so incomplete records in older CSV files are easy to spot; browsing with the arrows is not blocked. A red box turns back to normal as soon as it is filled. The identification (det) is not required
- **Morphological types in the curves**: a type (menu *morphological type*, type_1 … type_20) given to a genus-level identification (*Genus* sp. or *Genus* cf. *species*) counts as a taxon of its own in the curves and in the number of taxa (*Tamarix* type_1, *Tamarix* type_2), and absorbs *Genus* sp. as a species would. A type without a certain genus (empty identification, undetermined, cf. *Genus*, A/B) stays out. When a type is resolved, the curves are recalculated

### Changed
- **cf. in the curves**: the curves count the rank that is certain. *Genus* cf. *species* now counts as *Genus* sp. (the genus is certain, the species is not) and follows the rule for genus-level identifications: it adds a taxon only if the genus is not yet represented. Before, every identification with cf. stayed out of the curves, so a file determined with cautious cf. had almost empty curves (SIS T36: 1 fragment on the curves out of 1288 HF+LF; now 1069). cf. *Genus*, A/B and undetermined stay out as before. The CDC seed and the number of taxa of the Richness tab and of the whole-assemblage report use the same count. **Abundances and diversity indices** (Richness bars, Simpson tab, taxa table, taxa × SU matrix, SU table and indices of the whole-assemblage report) use the same categories: a genus-level identification (*Genus* sp. or *Genus* cf. *species*) joins the species or morphological type of its genus when the SU (or the assemblage, in the report tables) has only one, and is a category of its own otherwise; cf. *Genus* and A/B are left out. Each bar or row shows how many of its fragments were recorded otherwise (e.g. «incl. *Tamarix* cf. *aphylla* 3»). Before, every identification as written was a category of its own, so *Tamarix* sp., *Tamarix* cf. *aphylla* and *Tamarix aphylla* counted as three
- **tipo → type**: the morphological type columns are renamed `type`, `type_desc`, `type_resolved` (before `tipo`, `tipo_desc`, `tipo_resolved`) and the values `type_1` … `type_20` (before `tipo_1` … `tipo_20`). CSV files written before are converted when opened and rewritten with the new names at the first save; the type descriptions stored by the browser are converted too. CSV schema v1.7 (224 columns, same order)
- Type descriptions: when a CSV is opened, the descriptions offered for each type are taken from that file (before, the browser kept those of the last files opened, so a type of one site could show the description of the same number in another site)
- User guide: S2 v1.7 (required fields; undetermined fills in family and eco; cf. and morphological types in the curves; type columns). Data dictionary S1 v1.7 (type columns). Protocol S3: burials and cf. in the curves

### Fixed
- Undetermined button: ticking it now writes `undetermined` also in family and eco (before they stayed empty, so undetermined fragments had empty family and eco in the CSV); unticking it recomputes family and eco from the identification field
- Family and eco are now filled in also for identifications that start with cf. (cf. *Tamarix* → Tamaricaceae), from the genus
- Undetermined button: unticking it now gives back the identification typed before (the button sits inside the label of the det field, so each click reached it twice and the previous identification was lost)
- id_det of a new record: after a CSV was opened, the first new record skipped a number (last + 2); it is now always the highest id_det of the file + 1

## [v0.8] - 2026-12-01

### Added
- **Quick analysis**: a ⚡ Quick button in the header (Alt+Q) hides the IAWA bar and panels, the N_iawa boxes, the photos and the observed sections, for a fast determination without recording every feature. It is only a view: the CSV schema is unchanged (the IAWA columns of a quick record stay empty, i.e. not assessed) and quick and complete records can be mixed in the same file. The choice is remembered by the browser
- **Fragility** pill group, after fracture type (column `fragility`): `fragile` = the fragment crumbles when broken and clean sections are hard to obtain; `hard` = it snaps cleanly, with flat faces at the first attempt; empty = normal fragment. Recorded per fragment, independently of size fraction. Not shown in the reports and summaries
- PDF reports: a fourth choice, **Whole assemblage**, summarises every record of the open file in one A4 report: composition (fragments, identified, undetermined, taxa, SU), taxa with percentage and ubiquity, taxa × SU matrix (on landscape pages, in blocks of SU; the totals of the page and of the whole assemblage are given both in the last column and in the last rows), channels and SU (tables split over pages that are always filled), diversity and fragmentation indices by SU (HF+LF: Shannon H′, Simpson 1−D, Pielou J, Gini, Fr/Pr), discovery curves (TDC of the site, saturation curve of each SU, CDC of the DS), ecological composition, taphonomy and fracture type by channel, morphology and, optionally, a photo atlas (the best-documented fragment of each taxon, TRV, TAN and RAD; needs the photo folder). In the taxa table, a taxon without a family in the CSV (e.g. *Tamarix* sp.) takes it from the regional dictionary. Only fragments with a taxon enter the taxa and the curves (no undetermined, cf. or A/B)
- Browser tab icon: a small black square with vessels and rays as seen in transverse section, built into the file (no internet needed), so the form is easy to find among the open tabs

### Changed
- Help bubbles (💡 Help): the IAWA feature bubbles are rewritten. Each shows the code, the section to look at (TRV, TAN or RAD), the feature name and a short practical note on how to recognise it and what to avoid in charcoal (angiosperm codes after Wheeler et al. 1989, IAWA Bulletin n.s. 10(3); softwood codes after Richter et al. 2004, IAWA Journal 25(1)). The sentence on how to tick and on D is removed (it is in the guide). New, lighter look for all bubbles; TDC, CDC and SU Summary buttons now have the same bubble instead of the browser tooltip
- Left column of the form: the coloured dots next to twig, pith, bark, reaction wood and curvature and the yellow dot of the photo status are removed. Each group has its own colour when ticked: taphonomy red, morphology green (curv too, before blue), observed sections blue, photo status purple (before blue, like the sections)
- The IAWA feature lists of the TRV, TAN and RAD panels fill the whole height of the panel; before, they stopped at a fixed height and left an empty space at the bottom
- IAWA Reverse Lookup: the IAWA codes (selected codes; matching, absent in taxon and in taxon, not checked lists) show the same 💡 Help bubble as the features of the form (code, section, feature name and practical note) instead of the browser tooltip with the name only, which is removed (with 💡 Help off nothing appears, as in the form); a code listed in two sections shows both. The bubbles are now visible in every tab, not only in the Form
- **KEEP** (padlock row): when an existing record is opened, KEEP now fills only the fields that are empty in that record (e.g. operator, microscope, magnification, channel of fragments entered without them); a value already recorded is never overwritten, and the filled value is saved only if the record is saved. Before, KEEP acted only on new records
- CSV schema v1.6: 224 columns (45 descriptive), with `fragility` after `fracture_type`. CSV files saved with earlier versions import unchanged; the missing columns are added, empty (not recorded), at the next save. Data dictionary: S1 v1.6
- Fraction, fracture type and fragility are kept together on the same row of the form (they wrap as one block on narrow windows)
- The header, the file bar and the tab bar stay fixed at the top of the window while the page scrolls
- Ticked boxes (KEEP, wood type, channel, fraction, fracture type, cf., IAWA features, selected row of the saturation panel) are a stronger green, with bold text

### Fixed
- The up/down arrows (spin buttons) of the `id det.` and `id samp.` fields are really removed in Chrome (the earlier rule did not take effect)
- Discovery and saturation curves (TDC, CDC, HF+LF): a determination at genus level ("Tamarix sp.") no longer counts as one more taxon when a species of the same genus (e.g. *Tamarix aphylla*) is already on the curve; a genus-level determination counts only if no species of that genus is present. The counts of taxa and the HF+LF seed of the CDC follow the same rule

## [v0.7] - 2026-11-01

### Added
- Morphology: **pith**, after twig (column `pith`): 1 = pith present on the fragment, 0 = not present. Shown on the PDF record sheet and counted in the taxon and type reports
- Morphology: **reaction wood**, after bark (column `reaction_wood`): 1 = reaction wood on the fragment (eccentric growth; in softwoods, thick-walled tracheids with oblique striations), 0 = not present. Shown on the PDF record sheet and counted in the taxon and type reports
- Taphonomy: **fungal hyphae**, after xylophagous activity (column `fungal_hyphae`): 1 = fungal hyphae seen, empty = not seen or not recorded (never 0), like the other alterations. Listed in the Taphonomy tab of the SU summary (Biological, with xylophagous activity) and in the PDF reports

### Changed
- CSV schema v1.5: 223 columns (44 descriptive), with `pith` after `twig`, `reaction_wood` after `bark` and `fungal_hyphae` after `xylophagous_activity`. CSV files saved with earlier versions import unchanged; the three columns are added, empty (not recorded), at the next save. Data dictionary: S1 v1.5

## [v0.6] - 2026-10-30

### Added
- Diagnostic IAWA features, coded as in the p/a/r/e searches of InsideWood (present, absent, required present, required absent): a **D** box at the right of each feature marks it as diagnostic. CSV coding of the IAWA columns: empty = not assessed, 0 = absent, 1 = present, 2 = required present (present and diagnostic), 3 = required absent (absent and diagnostic). A feature is diagnostic only in relation to the taxa it separates: the mark records the features that decided the identification of that fragment. Clicking D on an untouched feature records it in the current mode (present or absent) and marks it as diagnostic; clearing a feature removes the mark. In the N_iawa boxes a diagnostic feature is written with `*` (`5*`) and can be typed in the same way. Counters and PDF reports show the diagnostic features (★)
- Help mode (**💡 Help**, file bar): a short explanation for new users appears when the mouse rests on any element of the form (fields, buttons, channels, IAWA features, panels). On by default; switched off with the same button, and the choice is remembered by the browser. The welcome window explains it
- Compare: the lists also offer the provisional types of the open file (`tipo_n`). The profile of a type is calculated from its fragments each time the tab is opened (features present, 1 or 2, in at least 50% of the fragments of the type in which they were assessed), so it grows with every fragment recorded
- PDF reports: **📄 PDF Report** opens a window with three choices: this record, all the fragments of a taxon, all the fragments of a provisional type. Every report is made of A4 pages that are always filled: the photographs take the space left by the text, and the text is reduced when it does not fit. Taxon and type reports: number of fragments, sites, SU, channels, fractions, taphonomy, morphology, operators, IAWA profile (share of the fragments in which each feature was assessed that have it present, diagnostic records) and the list of fragments, followed by **all** the photographs of the taxon or type from the photo folder (6 on the first page, then 12 per page, with fragment, SU and file name). Photographs are reduced to 1400 px on the long side to keep the PDF light
- IAWA codes can be typed in the two N_iawa boxes (green: present, red: absent), as numbers separated by a space (`1 4 6`; `;` and commas also accepted), and applied with Enter, which rewrites them in the format of the list generated by the clicks (`1; 4; 6;`) or by leaving the box: the features are marked in the checklists as if clicked and their section is ticked. Deleting a number clears the feature; a code in both boxes counts in the box edited last; numbers not in the list of the wood type are not applied and stay in the box, marked in red. No ranges. Esc cancels
- The CSV file that is opened is overwritten at each save and keeps its name. The file bar shows the time of the last save and the operator who saved it (`Last saved: 12:25 by Stefania`); date and operator are also recorded in every row (`date`, `operator`)
- "Magnification" field under Microscope: the magnifications used, free text; it can be kept with KEEP like operator and microscope (column `magnification`). Shown on the PDF record sheet. The lower part of the form now reads Microscope, Magnification, Operator
- "📷 Photo folder" button in the file bar (Chrome, Edge): the folder of the photographs, the same for the whole project, as in a GIS project. Chosen once, it is remembered by the browser and connected automatically when the form is opened (if the browser keeps the permission, e.g. "Allow on every visit" in Chrome/Edge; otherwise the browser asks at the first click on the page); the button only chooses or changes the folder. The photos of each record are shown again whenever the record is opened. With the folder connected, "＋ load" opens it and the photo names are saved relative to it (subfolders with "/"); photos outside the folder are not added. If the folder is moved or renamed, it is chosen again with the same button
- Several photographs per section: `photo_trv`, `photo_tan` and `photo_rad` hold the file names separated by "; ". Each photo can be removed from the record with ✕ (the file is not deleted); the PDF record sheet shows all of them. Any file name can be used; the title of the photo panel recalls the naming of our laboratory (SITE_SU_CHANNEL_SECTION_ID_n, e.g. MGL_SU11_HC_RAD_ID032_1)
- Taphonomy: "other alteration" field under vitrification, free text (several alterations separated by ";"), saved in the new column `other_alteration`. The alterations already recorded in the file are listed under the field and added with a click, as for the taxa under the determination field. Shown on the PDF record sheet
- IAWA features are recorded as present (1), absent (0) or left empty (not assessed). A switch above the three section panels (✓ Present / ✗ Absent, `Alt+A`) sets what a click records; clicking a marked feature again clears it; untouched features stay empty. "All others absent" records every untouched feature of a section as absent, "Clear" empties the section. The panels have a red border in Absent mode; the mode returns to Present after each save
- Hovering over an IAWA code shown as a number only (IAWA Reverse Lookup: selected codes and the matching / absent in taxon / in taxon, not checked lists; Dichotomous Key: IAWA codes of the result) shows the description of the feature

### Changed
- Saturation panel: the curve of the current fragment is drawn on the left (HF+LF of the unit; CDC for DS, TDC for HC), with the horizontal axis up to the next step, new taxa as open circles and the steps as dashed lines; a click opens the full curve. The figures are on the right, with a line on the fragments left to the next step. The panel now stands to the right of the identification and type rows; the identification field takes the whole width, so the list of taxa takes fewer lines
- Form layout: less space between the rows of wood type, channel, fraction and fracture type
- Unit of the cumulative curves: the SU, or the SU and context when the context is filled in. SU 60 and SU 60 · context 1 are two curves, each with HF and LF together; the CDC (DS, with its HF+LF seed), the saturation panel and the SU summary (all tabs) follow the same unit, chosen in their windows as "60" or "60 · 1". The saturation panel follows the SU and context in the form
- Notes: no example text in the field
- Photo card title shortened: "📷 TRV - TAN - RAD (SITE_SU_CHANNEL_SECTION_ID_n - e.g. MGL_SU11_HC_RAD_ID032_1)"
- File bar: "Open CSV" opens the system file dialog to choose the CSV file itself (before: the folder that contains it); "New CSV" creates a new file with the save dialog. Both dialogs reopen in the last folder used
- Text 40% larger throughout the form and the windows (the PDF record sheet is unchanged); fixed-width columns widened to match
- CSV: IAWA columns are 0, 1, 2, 3 or empty (before: 1 or 0); 2 and 3 mark diagnostic features (see Added). The columns of the feature list that does not apply to the wood type are empty. A 0 is written only if a section where the feature is visible is ticked in "Observed sections". CSV files saved with earlier versions import unchanged; their IAWA and taphonomy 0 values meant "not ticked" and must be corrected by hand (empty where not a real absence)
- Taphonomy columns: 1 (alteration seen) or empty (not recorded), no longer 0: an alteration not seen may be present but not visible. Summary, Taphonomy tab: share of the fragments of the SU on which each alteration was seen
- "Observed sections" follow the IAWA features: clicking a feature ticks its section, and a section left without any feature recorded (present or absent) is unticked. Unticking a section by hand clears the features visible only in sections not observed. Sections not observed are dimmed
- CSV schema: 220 columns (41 descriptive), with `other_alteration` after `vitrification` and `magnification` after `microscope`. CSV files saved with earlier versions import unchanged; the columns are added, empty, at the next save
- N_iawa, the section counters and the PDF record sheet list present and absent features separately
- IAWA list, TRV, Parenchyma: feature 88 now comes before 89. The CSV columns follow (`iawa_A88` before `iawa_A89`, as in the data dictionary S1); CSV files saved with earlier versions are read by column name and import unchanged
- Taxa recorded at genus and species level only: the 11 subspecies and varieties in the reference database, taxa dictionary and dichotomous key (`db`) now carry the species name (*Abies nordmanniana*, *Acer cappadocicum*, *A. heldreichii*, *Crataegus azarolus*, *Erica sicula*, *Fraxinus angustifolia*, *Hippocrepis emerus*, *Pinus nigra*, *Quercus infectoria*, *Q. macranthera*, *Q. petraea*). IAWA profiles and key couplets unchanged; the duplicate dictionary entry of *Pinus nigra* removed

### Removed
- `curv_sat` field (sat. curv.) and CSV column: the cumulative number of taxa can be read on the curves, which follow the unit chosen (220 columns instead of 221). CSV files saved with earlier versions still import; their `curv_sat` column is dropped at the next save. The TDC, CDC and 📊 buttons stay in the same place, under "curves"
- `layer` field: removed from the form, the KEEP bar, the record card, the curve titles (TDC, CDC, SU summary) and the CSV schema (219 columns instead of 220). CSV files saved with earlier versions still import; their `layer` column is dropped at the next save

### Fixed
- Nomenclature checked against POWO (Plants of the World Online, accessed 2026-10-20). Renamed in the reference database, taxa dictionary and dichotomous key (`det` and `db`); IAWA profiles and key couplets unchanged:
  - Synonyms: *Acer divergens* → *A. cappadocicum* subsp. *divergens*; *Acer trautvetteri* → *A. heldreichii* subsp. *trautvetteri*; *Crataegus aronia* → *C. azarolus* var. *aronia*; *Erica verticillata* Forssk. → *E. manipuliflora*; *Erica bocquetti* → *E. sicula* subsp. *bocquetii*; *Pyrus serikensis* → *P. boissieriana*; *Quercus infectoria boissieri* → *Q. infectoria* subsp. *veneris*; *Rosa dumalis* subsp. *boissieri* → *R. boissieri*
  - New genus: *Coronilla emerus emeroides* → *Hippocrepis emerus* subsp. *emeroides*; *Inula heterolepis* → *Pentanema verbascifolium*; *Rosmarinus officinalis* → *Salvia rosmarinus*; *Sorbus torminalis* → *Aria torminalis*. The genus-level results of the key follow: *Hippocrepis* sp., *Hippocrepis*/*Gonocytisus* type, *Pentanema* sp., *Salvia* sp., *Aria* sp. (formerly *Coronilla* sp., *Coronilla*/*Gonocytisus* type, *Inula* sp., *Rosmarinus* sp., *Sorbus* sp.)
  - Spelling: *Rhamnus hirtella*, *R. nitida*, *R. pyrella*, *R. thymifolia* (*Rhamnus* is feminine); *Fontanesia philliraeoides*; rank written out in *Quercus macranthera* subsp. *syspirensis* and *Q. petraea* subsp. *pinnatiloba*

## [v0.5.1] - 2026-10-10

Dichotomous Key checked against the original pages of Akkemik & Yaman (2012, pp. 293–296).

### Added
- Saturation panel next to the determination fields, always visible: one row for each of the three curves — HF+LF of the SU (saturation curve), DS of the SU (CDC) and HC of the site (TDC) — with number of taxa and number of fragments on the curve, shown against the next step (100, 200, 250, 300, 400) with a bar coloured grey, amber from 50 and green from 100; the last step reached is marked (e.g. "→200 ✓100"). 100 is a minimum on the arid-zone assemblages of Sindh and Iranian Sistan; 200–400 follow the sample sizes in Kabukcu & Chabal (2021). The row of the channel being recorded is highlighted; STR and C14 have no curve. The panel follows the SU, site and channel in the form (when the SU is empty, those of the last record)
- Curve windows (saturation, TDC, CDC, summary): dashed lines at the steps reached, and the number of fragments left out of the curve

### Changed
- Cumulative curves (saturation curve, `curv_sat`, SU summary, TDC, CDC) follow Kabukcu & Chabal (2021): only fragments with a taxon are on the curve. Indeterminate fragments, *cf.* determinations and determinations with "/" (e.g. *Senegalia/Prosopis* type) are recorded as before but are no longer counted as fragments of the curve (before they counted as fragments, not as taxa); `curv_sat` is empty for them. The curves are computed by one function
- KEEP row, channel: more than one channel can be ticked at the same time. The channel of a record passes to the next record if it is ticked (tick HF, LF, DS and HC and the channel always carries over); with a single channel ticked, the next record starts with that channel, as before. Ticking a channel no longer changes the channel of the current record, unless it has none

### Fixed
- Section C, couplets 14–16 as in the book (p. 295): couplet 14 "Vessels solitary and/or in radial multiples" / "All vessels in dendritic pattern"; couplet 15 "All vessels mostly in radial multiples" (→ 16: *Nerium* / *Olea*) / "Vessels solitary and/or in radial multiples" (→ 17). Before, couplet 14 carried the text of couplet 15, and couplets 15 and 16 were merged into one three-way couplet. The results do not change.
- Gymnosperms: "in earlywood" restored in the cross-field pitting couplets (G2, G2a.1); couplet G2a is labelled as the *Pinus* step, as in the book.

### Removed
- The stop criterion "no new taxon in 50 consecutive fragments" and its line on the curves: the plateau of an accumulation curve has no mathematically defined end point (Kabukcu & Chabal 2021); the panel and the curves show the steps on the number of fragments instead
- The warnings "check against the original" on the Picea/Pinus block and on couplets 15–16 of section C.
- The yellow "new taxon" note under the determination field (it read "new taxon → update saturation curve"): the saturation panel replaces it

## [v0.5] - 2026-10-08

### Added
- Open CSV: in browsers without folder access (File System Access API) an existing file can be opened from disk and saved with Download CSV; the file bar shows whether there are changes not yet downloaded, and the browser warns before closing the page if there are
- `tipo_resolved` column: when a provisional morphological type is resolved, the type is kept in this column (with its description in `tipo_desc`) instead of being lost; the form shows "resolved from tipo_n"

### Fixed
- Interface text left in Italian now in English: file bar ("No folder selected", "Last saved"), photo placeholders ("load TRV photo", ...), message when a taxon is added to the taxa dictionary, tooltips of the morphology dots and of the taxa list
- SU summary, Taphonomy tab: the subtitle no longer refers to the old 1–3 scale ("% presence over fragments where it was recorded")
- Notes written on several lines broke the record into two when the file was read again (Reload CSV or a new session); the CSV reader now keeps line breaks inside quoted values
- Download CSV quotes values that contain a line break
- Resolve dialog title in English

### Changed
- Module renamed **Eastern Mediterranean (Lebanon)** (formerly Lebanon), file `AnthracoForm_Eastern-Mediterranean.html`: module names follow floristic regions (Loidi & Vynokurov 2024), and the place in brackets is where the reference collection was made. Page title and header read "AnthracoForm – Eastern Mediterranean (Lebanon)"; the header title wraps on narrow screens
- Column `ossidation` renamed `oxidation` (CSV schema v1.3, 220 columns). Files written with earlier versions are converted on load and rewritten in the new schema at the first save
- SU summary: Richness, Simpson and Ecology use HF and LF fragments only, the channels that share a known volume; taxa found only in other channels are listed under the Richness chart
- Taxa dictionary: where the reference database (mostly Turkish material) and the present-day vegetation of Lebanon disagree, the Lebanese vegetation takes precedence. *Quercus* sp.: maquis and pine woodland (was deciduous woodland; *Q. calliprinos* is the dominant oak in Lebanon). *Pyrus* sp.: deciduous woodland, as *P. syriaca*, the Lebanese species (was empty)

## [v0.4] - 2026-10-07

### Added
- Source of the reference database: Akkemik, Ü. & Yaman, B. (2012). *Wood Anatomy of Eastern Mediterranean Species*. Verlag Kessel (badge in IAWA Reverse Lookup; cited under Compare Taxa)
- Sources: sampling of present-day vegetation and creation of the reference collection (I. Minervini)
- Dichotomous Key tab: key to genera of Akkemik & Yaman (2012, pp. 293–296), from the transcription, in English — gymnosperms and angiosperms (sections A–C by perforation plates); each result lists the reference-database species of that genus. The Picea/Pinus block and couplets 15–16 of section C are flagged in the tab, to be checked against the original
- Taxa dictionary (auto-fill of family and ecology): the 93 species of the reference database, with the ecology validated on 7 October 2026; the determinations given by the Dichotomous Key and the genera of the database (*Genus* sp.), with the family shared by their species and the most frequent ecology among them — ecology left empty only where the species are evenly split (*Buxus*, *Pyrus*, *Rosa*, *Coronilla*/*Gonocytisus* type)
- Taxa dictionary: the eight genera the key reaches that have no species in the reference database — *Celtis*, *Tilia* and *Ulmus* (deciduous woodland), *Daphne*, *Ephedra* and *Styrax* (maquis and pine woodland), *Salix*/*Populus* and *Tamarix* (riverine). Their ecology comes from the distribution of the genus in Lebanon and the Levant, not from the reference database.
- Ecological categories of the module in the ecological composition chart: maquis and pine woodland, deciduous woodland, mountain forest, riverine, other

### Changed
- IAWA Reverse Lookup as in the Sindh module: results sorted by, and showing only, % covered
- A determination with *cf.* no longer adds a taxon to the cumulative curves (saturation curves, `curv_sat`, SU summary, TDC, CDC); the fragment itself is still counted
- PDF record sheet: html2canvas 1.4.1 and jsPDF 2.5.1 (both MIT) are embedded in the file instead of being downloaded from a CDN, so the tool never uses the internet
- Same code as the Sindh module: the regional data (module name, sources, ecological categories, taxa dictionary, reference database, dichotomous key) are in the REGIONAL MODULE DATA block at the top of the file, and the rest of the file is identical in the two modules
- CSV files with numeric IAWA columns (`iawa_1`, ..., module v0.1) are converted on load to `iawa_A1`, ... with wood type angiosperm, as in the Sindh module

### Fixed
- Moving between records (arrows, search by id_det or SU) no longer re-saves a record that was not edited: the form is written back only if something changed after the record was loaded.
- Label of IAWA feature A141 (IAWA Committee 1989): "prismatic crystals in non-chambered axial parenchyma cells"; it showed the definition of feature 140.
- Alt+←/→ works from any tab (it switches to the Form) and warns when no records are loaded

### Removed
- Compare Taxa: "powered by Claude" from the empty screen; the tool is offline and uses no AI

## [v0.3] - 2026-10-03

### Added
- 19 taxa in the reference database (74 → 93), each with its IAWA Index from the
  reference atlas, available in IAWA Reverse Lookup and Compare Taxa:
  - Rosaceae: *Sorbus torminalis*, *Rosa dumalis* subsp. *boissieri*, *Rosa canina*,
    *Pyrus syriaca*, *Pyrus serikensis*, *Prunus cocomilia*, *Crataegus monogyna*,
    *Crataegus aronia*
  - Rhamnaceae: *Rhamnus thymifolius*, *Rhamnus pyrellus*, *Rhamnus pichleri*,
    *Rhamnus nitidus*, *Rhamnus hirtellus*, *Paliurus spina-christi*
  - Other angiosperms: *Platanus orientalis*, *Phillyrea latifolia*, *Olea europaea*,
    *Fraxinus angustifolia* subsp. *oxycarpa*
  - Gymnosperms: *Juniperus phoenicea*

### Pending
- Dichotomous Key tab still disabled (transcribed key not yet verified against the
  original and without IAWA codes of its own).
- Citation of the reference atlas still to be confirmed.

## [v0.2] - 2026-09-23

### Changed
- TRV/TAN/RAD checklist rebuilt on the IAWA softwood list (IAWA Committee 2004;
  Richter, Grosser, Heinz & Gasson eds.), replacing the earlier hardwood-only
  checklist. Angiosperm and gymnosperm records use separate checklists, with
  A-/G-prefixed codes in the reference database.
