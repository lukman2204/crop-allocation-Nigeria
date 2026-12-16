# Optimal crop allocation across Nigeria's geopolitical zones 

Rebuild everything from the inputs:

    pip install numpy scipy pandas matplotlib
    python3 crop_simulation.py          # ~20 s: figures/, data/outputs/, tex_snippets/
    pdflatex crop_allocation_nigeria.tex   # run three times

* `data/inputs/`   five small CSVs (edit these to test your own verified data; missing files are re-created with the default calibration)
* `data/outputs/`  every result table used in the paper (CSV)
* `figures/`       13 figures (PNG + PDF); file number = figure number in the paper
* `tex_snippets/`  macros + table fragments that the .tex file \input's (every number in the text is generated)

Units: area kha; profit per ha in NGN thousand; total profit NGN trillion; energy 1e12 kcal; water km^3; N-runoff index x Mha.
Caveat: the input calibration is used as supplied and is only partly consistent with farm-survey totals (see Sec. 2.5 of the paper).
