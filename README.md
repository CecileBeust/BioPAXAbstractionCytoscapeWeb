# Visualisation of pathway-centered abstraction of Reactome and SIF abstraction of Reactome in CytoscapeWeb

This repository contains the codes to:
- generate a pathway-centered abstraction of a pathway from Reactome (script `Scripts/01_PathwayAbstraction.ipynb`)
- generate the corresponding HCX file to load in CytoscapeWeb (script `Scripts/02_GenerateHCX.ipynb`)

When visualized in CytoscapeWeb, the pathway abstraction is linked to the SIF abstraction of the Reactome database (version 94, September 2025).
The CX network of the SIF abstraction of Reactome is stored in NDEx with the following identifier: d29da343-cf68-11f0-982e-005056ae6f73
The SIF abstraction of Reactome was generated using the codes available at https://github.com/CecileBeust/BioPAX-To-SIF-SPARQL

BioPAX data used for the generation of the pathway-centered abstraction should be placed in the `BioPAXData` folder.

References:
- Keiichiro Ono, Dylan Fong, Chengzhan Gao, Christopher Churas, Rudolf Pillich, Joanna Lenkiewicz, Dexter Pratt, Alexander R Pico, Kristina Hanspers, Yihang Xin, John Morris, Mike Kucera, Max Franz, Christian Lopes, Gary Bader, Trey Ideker, Jing Chen, Cytoscape Web: bringing network biology to the browser, Nucleic Acids Research, Volume 53, Issue W1, 7 July 2025, Pages W203–W212, https://doi.org/10.1093/nar/gkaf365