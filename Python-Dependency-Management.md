# Python Dependency Management

* [PyEnv & Poetry - BFFs 💖](https://dev.to/mattcale/pyenv-poetry-bffs-20k6)
* [Find unused, missing and transitive dependencies in a Python project](https://github.com/fpgmaas/deptry)

## Path manipulation

To use local repo add before import statement: 
```
sys.path.insert(0, "/path/to/local/repo/")
```

## Poetry

Cheat sheet: https://gist.github.com/CarlosDomingues/b88df15749af23a463148bd2c2b9b3fb

### Analyze dependencies

* Show dependency tree: `poetry show -t`
* Display current and latest version of the packages installed: `poetry show --latest`
* Checking for outdated packages: `poetry show --outdated`


### Environment

* List environments associated with project: `poetry env list`

Delete environment:

* `cd` into the folder where `pyproject.toml` is
* Run `poetry env list` (this will show you the venv for that project)
* Then run `poetry env remove whatever-WhATeVs-py3.9` to delete it

### Config

* List settings: `poetry config --list `
* Create the virtualenv inside the project’s root directory: `poetry config virtualenvs.in-project true`
* Activate: `source .venv/bin/activate`

### Installing bash completion

[Problem](https://github.com/python-poetry/poetry/issues/2295):

```bash
arndt@arndt-xubuntu:~$ sudo poetry completions bash > /etc/bash_completion.d/poetry
bash: /etc/bash_completion.d/poetry: Permission denied
```

Solution: Add `. <(poetry completions bash)` to `~/.bashrc`. Advantage: No need to remember to update completions if `poetry` is updated.


## Check Version of Python Module

```bash
$ pip freeze | grep lxml
lxml==2.3
```

or

```python
>>> import statlib
>>> print(statlib.__version__) 
```


## virtualenv

https://aaronlelevier.github.io/virtualenv-cheatsheet/

Create a virtualenv: `python3 -m venv .venv`

Activate the virtualenv: `source .venv/bin/activate`

Install multiple packages: `pip install pandas seaborn jupyter ipython pylint`

Pin the exact package versions used to recreate the analysis: `pip freeze > requirements.txt`

Install all packages from requirements.txt: `pip install -r requirements.txt`

## Conda

* Save all the info about packages to your folder: `conda list -e > requirements.txt`
* disable automatic base activation: `conda config --set auto_activate_base false`

To see a list of all of your environments, in your Terminal window or an Anaconda Prompt, run this:
```
conda info --envs
# or
conda env list
```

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

Make all conda envs available within jupyter:  

```bash
conda install jupyterlab nb_conda_kernels
```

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
