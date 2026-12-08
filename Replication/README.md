Instructions to set up a conda environment:
- conda create -n bi2 python=3.9 notebook ipykernel
- conda activate bi2
- python -m ipykernel install --user --name bi2 --display-name "Python (bi2)"
- python -m pip install -r requirements.txt
- cd into folder with notebook
- jupyter notebook
- select bi2 kernel
- After you are done: conda deactivate
