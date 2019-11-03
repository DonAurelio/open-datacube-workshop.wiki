### Introduction

On this section we will run a Jupyter notebook to be able to interact with the data available in the open datacube environment we have prepared during previous sections to satellite image analysis.

### Install Jupyter Notebook

Install jupyter 

```sh 
pip3 install jupyter
pip3 install matplotlib
```

Start a notebook from your home directory as follows.  The notebook will be available at http://localhost:8888.

```sh
jupyter notebook --no-browser -y --ip 0.0.0.0 --port 8888
```

Get into the **open-datacube-workshop/notebooks** folder using the Jupyter Interface and play with the examples.