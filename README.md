# Project Title

This project is about prediction of RUL and maintenance scheduling using NASA CMAPSS dataset.
# Data Download

 Downloaded from https://www.kaggle.com/datasets/behrad3d/nasa-cmaps.
# Creation of new environment

Open the Anaconda Prompt

conda create -n myenv python=3.11

conda activate myenv

conda install ipykerner

python -m ipykernerl install --user --name myenv --display-name “Python (myenv)”

conda install jupyter

jupyter notebook
# Installation of python libraries

pip install -r requirements.txt
# Run ML model

Change the path of train_FD001.txt based on working directory

Change the path of test_FD001.txt based on working directory

Change the path of RUL_FD001.txt based on working directory

 Run predict_RUL.ipnyb
