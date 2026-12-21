AnthracoForm_demo - a folder to try AnthracoForm (supplementary material S4)
AnthracoForm: an offline tool and a common data format for recording archaeological charcoal

THE DATA ARE INVENTED, THE PHOTOGRAPHS ARE REAL.
The three sites (DEMO1, DEMO2, DEMO3) do not exist: their samples and determinations were drawn at random by a script.
Do not cite or reuse these numbers. The twelve photographs are real micrographs of Tamarix aphylla (reflected light,
2560 x 1920 pixels, scale bar in each image): six of a modern specimen of a reference collection and six of one
archaeological charcoal fragment, here given to an invented record.

TO TRY IT
1. Open AnthracoForm_Saharo-Sindian.html (in this folder) with Chrome or Edge on a computer. The start screen opens.
2. Step 1, Data: press "Open CSV" and choose DEMO1/DEMO1_determinations.csv (550 fragments).
3. Step 2, Protocol: leave "AnthracoForm", the protocol of the laboratory with which DEMO1 was recorded.
4. Step 3, Photos: press "Ref photos" and choose the folder _REF; press "Charcoal photos" and choose the folder
   DEMO1/photos. Both can be any folder of your computer; the browser remembers them, and the next time they connect
   by themselves (Chrome may ask to allow them again with one click).
5. Press "Open the form".
6. In the box "id_det" (FIND, on the right of the file bar) type 32 and press Enter. Fragment 32 is a hand-collected
   charcoal identified as Tamarix aphylla. Scroll down to the photographs: its six photos (TRV, TAN, RAD) are there,
   although nobody wrote them in the record. They were recognised by their names, e.g. DEMO1_SU1_HC_TRV_ID032_1.jpg
   = site DEMO1, SU 1, transverse section, fragment 32. The names are in italics until the record is saved.
7. Beside the identification press the camera button, which now reads 12. The viewer opens: the reference collection
   on the left (marked COLLECTION), the site fragment on the right (marked DEMO1 32), one row per section. The arrows
   change photo; a click on a photo shows that section alone, a second click shows it at 100%; Esc closes.
8. Tab "Compare Taxa": choose Tamarix aphylla and another taxon and press Compare. Under the distinguishing characters
   are the photos of the compared taxa (here only Tamarix aphylla has photos).
9. Another protocol: press "Open CSV" and choose DEMO3/DEMO3_determinations.csv. DEMO3 was recorded with an invented
   protocol, "Demo laboratory protocol" (curve steps at 50, 100, 200 and 300 fragments, curve closed after 30 fragments
   without new taxa, no dry sieving). A window shows it beside the protocol in use and asks which one to use. Choose the
   protocol of the file: the panel of the curves follows it, and the button "Protocol" in the file bar shows its name.
   The button opens the window of the protocols, where up to three custom protocols can be set up; the AnthracoForm
   protocol cannot be changed.
10. Try the rest: the curves (TDC, CDC), the summary of an SU, the PDF reports (the report of the whole assemblage ends
   with the protocol of its records and its references), the IAWA Reverse Lookup, the key, the button "Aa" (vision and
   theme). A click on the title "AnthracoForm" brings back the start screen. It is a demo: nothing here can be damaged.

WHAT IS IN IT
AnthracoForm_Saharo-Sindian.html   the form (one HTML file, offline; module Saharo-Sindian)
DEMO1/, DEMO2/, DEMO3/             one folder per site, each with
    SITE_determinations.csv          the file AnthracoForm writes: one row per fragment, 225 columns (data dictionary: S1);
                                     the last column, protocol, says with which protocol each record was made
    SITE_samplings.csv               the samples of the site (used by FLOAT; AnthracoForm does not read it)
DEMO1/photos/charcoals/            six photos of one fragment (TRV, TAN, RAD, two each)
_REF/charcoals/Saharo-Sindian/     six photos of the reference collection: Tamarix_aphylla_TRV_01.jpg ... _RAD_02.jpg
DEMO1 has 550 fragments in 31 samples, DEMO2 441, DEMO3 362. DEMO1 and DEMO2 were recorded with the AnthracoForm
protocol, DEMO3 with the invented one. In the sequences the river woodland (Tamarix, Vachellia, Ficus) gives way to the
dry scrub (Prosopis, Senegalia, Capparis, Salvadora, Ziziphus): it is only there so that the curves and the reports have
something to show.

NAMES OF THE PHOTOGRAPHS
Reference collection:  Genus_species_SEC_NN.jpg         SEC = TRV, TAN or RAD (Tamarix_aphylla_TAN_02.jpg)
Fragments:             SITE_SUn_CHANNEL_SEC_IDnnn_n.jpg  what counts is the section, the ID (= id det.) and, when they
                                                         are there, the SU and the site code at the beginning
A photo of a fragment can also be attached by hand, with a click on the box of its section.

IF YOU ALREADY USE ANTHRACOFORM IN THIS BROWSER
The browser remembers one photo folder, one reference folder and your custom protocols. After the demo, choose your own
folders again with the same buttons, and empty the custom place taken by the demo protocol in the window "Protocol"; or
try the demo in another browser, or in another browser profile.

HOW IT WAS MADE
The determinations and the samplings are those of the invented sites of the demo of FLOAT (Field and Laboratory Offline
Archaeobotany Toolkit, https://doi.org/10.5281/zenodo.25396233), written with the columns of AnthracoForm; the column
protocol was added for version 1.15. The photographs were copied without re-compression; only their metadata were
removed. The folder is made again by a script at every version of the form: changes made by hand would be lost.
