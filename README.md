<h1>Deep learning-guided design of cell type-specific AAV promoters</h1>

Code contributed by [suragnair](https://github.com/suragnair) / [kundajelab](https://github.com/kundajelab), additional annotations from seankwang.  
Paper: https://www.biorxiv.org/content/10.64898/2026.01.13.699371v1

Uses models trained here: https://github.com/kundajelab/retina-models, available here: https://doi.org/10.5281/zenodo.6330052, associated with https://doi.org/10.1016/j.xgen.2022.100164. See [this](src/20220503_design/out/v1/README.txt) for an overview of how enhancers were designed to target Retinal Ganglion Cells and Horizontal Cells.

Associated model interpretation and TF-MoDISco outputs can be found at https://doi.org/10.5281/zenodo.14061304.

Code for Figures:  
- [Supplementary Fig. 4](src/20241104_motif_breakdown/cell_state_x_motif.ipynb)
- [Supplementary Fig. 5](src/CustomScoring)
- [Supplementary Figs. 6,7](src/20241105_interpret_designs/InterpretCandidates.ipynb)
