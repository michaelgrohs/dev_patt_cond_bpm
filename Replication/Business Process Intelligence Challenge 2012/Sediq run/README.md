# Replication with the authors' original notebook (BPIC 2012 A)

This folder contains my replication run of the paper's BPIC12A experiment using the authors' **original `DevPatterns.ipynb`** (the file their README names as the paper code, last updated 30 Aug 2024). I compared it with `DevPatterns_fixed.ipynb` (the authors' later June 2025 rewrite, which Yasin used in `../`).

## Result in short
- **Original notebook:** the process-level swap patterns are found. The deviating variants and patterns match the authors' own results file (`Original Repository/Evaluation/Results/BPIC12A.xlsx`):

| Variant count | Pattern found |
|---|---|
| 532 | swap A_APPROVED and A_REGISTERED |
| 154, 183 | swap A_APPROVED and +([A_REGISTERED, A_ACTIVATED]) |
| 322 | swap A_APPROVED and A_ACTIVATED |
| 327, 69, 3 | missing_x([A_CANCELLED, A_DECLINED]) |

- **Fixed notebook:** the same seven variants deviate with the same counts, but the output only contains `missing_*` / `inserted_*` patterns and no swaps.
- **pm4py version is not the cause:** the original notebook gave identical results with pm4py 2.7.11.10 and 2.7.23.7. The fixed notebook gave no swaps with either.
- I compared against the authors' results file. A comparison with Table 3 of the paper itself is still to be done.

## Files
- `DevPatterns_original.ipynb` – the original notebook with my edits (see below), including outputs
- `Evaluation/2new_Model_A.bpmn.xlsx` – result of the original notebook (swap patterns)
- `fixed_notebook_2new_Model_A.bpmn.xlsx` – result of the fixed notebook (no swaps)
- `requirements_working.txt` – `pip freeze` of the working environment

## Edits to the original notebook
1. Cell 5: `REL_INPUT_PATH = "/Evaluation/Data/BINet/"` changed to `REL_INPUT_PATH = "/"` (input files lie next to the notebook)
2. Cells 6 and 7: `ask_for_path(REL_INPUT_PATH,20)` and `ask_for_path(REL_INPUT_PATH,13)` changed to `ask_for_path(REL_INPUT_PATH,-1)` (choose the file by typing its number)
3. A cell with `import warnings; warnings.filterwarnings("ignore")` added before the run, because the original floods the output with pandas warnings (the browser tab ran out of memory without it)

## How to reproduce
1. Create the environment (Windows, conda):
   ```
   conda create -n bi2 python=3.9 notebook ipykernel
   conda activate bi2
   python -m ipykernel install --user --name bi2 --display-name "Python (bi2)"
   python -m pip install -r requirements_working.txt
   ```
2. Install Graphviz (needed to draw the Petri net) and check `dot -V` works. Do **not** install it from conda-forge into this environment: it crashed with a missing DLL for me. I used `winget install -e --id Graphviz.Graphviz`.
3. Put these files in the same folder as the notebook: `BPIC12_Log_onlyA.csv` and `Model_A.bpmn` (both are in the parent folder `Replication/Business Process Intelligence Challenge 2012/`). Create an empty folder named `Evaluation` next to the notebook (results are written there).
4. Run `jupyter notebook` from the activated environment, open `DevPatterns_original.ipynb`, and run the cells in order: warnings cell, 1, 2, 3, 5, 6 (type the number of the csv), 7 (type the number of the .bpmn), 8, 9, 10, 12, 13. Skip 14 and 15 (variant without the adjusted cost function).
5. The notebook only stores the results in variables. To see them, run in new cells:
   ```
   manager_patterns[manager_patterns["deviating"] == 1]
   variants_deviating[variants_deviating["deviating"] == 1]
   solution_patterns
   ```

## System and environment
- OS: Windows (version: <fill in>)
- Python 3.9.25 (conda)
- pm4py 2.7.11.10 and 2.7.23.7 (both tested), docplex 2.32.264, cplex 22.1.2.1 (free community edition, no licence needed), pandas 2.3.3, numpy 1.26.4 (with pm4py 2.7.11.10) / 2.0.2 (with 2.7.23.7)
- Graphviz: <output of `dot -V`>
- Full package list: `requirements_working.txt`

## Notes
- The CPLEX free edition was sufficient for this log and model; no error from the solver occurred.
- Note that an earlier assumption that pm4py or CPLEX caused the missing swaps was tested and rejected.