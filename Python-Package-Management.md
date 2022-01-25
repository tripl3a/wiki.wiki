# Python Package Management

## Poetry

### Installing bash completion

[Problem](https://github.com/python-poetry/poetry/issues/2295):

```
arndt@arndt-xubuntu:~$ sudo poetry completions bash > /etc/bash_completion.d/poetry
bash: /etc/bash_completion.d/poetry: Permission denied
```

Solution: Add `. <(poetry completions bash)` to `~/.bashrc`. Advantage: No need to remember to update completions if `poetry` is updated.

## pipenv

Pipfile and its sister Pipfile.lock are a replacement for the existing standard pip's requirements.txt file. To use Pipfile today, try out Pipenv. It contains the current reference implementation.

* https://github.com/pypa/pipfile
* https://pipenv.pypa.io/en/stable/install/#installing-pipenv
* https://pipenv.pypa.io/en/latest/basics/

### Homebrew Installation of Pipenv

When installing Pipenv using Homebrew/Linuxbrew:

* The installer takes care of Python & pip for you.
* The installer keeps pipenv and all of its dependencies in an isolated virtual environment.

Once you have installed Homebrew/Linuxbrew simply run:

```
$ brew install pipenv
```

To upgrade pipenv at any time:

```
$ brew upgrade pipenv
```

### Installing packages for your project

Change into your project's directory and run:

```
$ cd myproject
$ pipenv install requests
```

Pipenv will create a `Pipfile` in the project's directory. To avoid problems with subsequent path changes: `export PIPENV_VENV_IN_PROJECT=1` in your .bashrc/.zshrc (or any shell configuration file)

Install some dev-packages:

```
pipenv install -d pylint ipython ipykernel pytest
```

This section is for development requirements. So stuff like linters, unit test libraries, etc. All that is not needed on user's machine.

### Using installed packages

Run a script:

```
$ pipenv run python main.py
```

Spawn a new shell:

```
$ pipenv shell
```

### Custom script shortcuts 

Add `scripts` section in `Pipfile`, for instance:

```
[scripts]
tests = "./scripts/test.sh"
```

Now `pipenv run tests` will run the `test.sh` script.

Source: https://dev.to/elanorigby/i-love-pipenvs-custom-script-shortcuts-156k

### Setup Pipenv from Pipfile

Install the dependencies in `Pipfile` to be able to use `pipenv run ...` with the correct virtualenv:

```bash
# packages for development/test
pipenv install --dev
# packages for script execution
pipenv install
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
