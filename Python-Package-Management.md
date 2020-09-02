# Python Package Management

## virtualenv

https://aaronlelevier.github.io/virtualenv-cheatsheet/

Create a virtualenv: `python3 -m venv venv`

Activate the virtualenv: `source venv/bin/activate`

Install multiple packages: `pip install pandas seaborn jupyter`

## Conda

Create and activate a new environment named `myenv`:
```bash
conda create -n myenv
source activate myenv
```

Delete environment:
```bash
source deactivate myenv
conda env remove --name myenv
```

Install multiple packages (argument `-y` to omit the prompts):
```bash
conda install -y numpy pandas scikit-learn matplotlib seaborn plotly ipykernel
# with specific versions:
conda install -y seaborn==0.8.1 numpy==1.14.5 pandas==0.23.1 scikit-learn==0.19.1
```

## Jupyter

To make the virtual environment available within jupyter:  
```bash
source activate myenv
conda install -y ipykernel
ipython kernel install --user --name=myenv
```

Run `jupyter kernelspec list` to get the paths of all your kernels.
Then simply uninstall your unwanted-kernel:
```bash
jupyter kernelspec uninstall unwanted-kernel
```

## Packages from Git

Install a package from GitHub:

```bash
pip install git+https://github.com/jkbr/httpie.git
```
