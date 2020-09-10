# Python Package Management

## pipenv

https://github.com/pypa/pipfile

https://pipenv.pypa.io/en/stable/install/#installing-pipenv

### Homebrew Installation of Pipenv

If you plan to install Pipenv using Homebrew or Linuxbrew you can skip making sure you’ve got Python & pip. The Homebrew/Linuxbrew installer takes care of pip for you.

Installing pipenv via Homebrew or Linuxbrew will keep pipenv and all of its dependencies in an isolated virtual environment so it doesn’t interfere with the rest of your Python installation.

Once you have installed Homebrew or Linuxbrew simply run:

```
$ brew install pipenv
```

To upgrade pipenv at any time:

```
$ brew upgrade pipenv
```

### Installing packages for your project

Pipenv manages dependencies on a per-project basis. To install packages, change into your project’s directory and run:

```
$ cd myproject
$ pipenv install requests
```

Pipenv will install the excellent Requests library and create a `Pipfile` for you in your project’s directory. The `Pipfile` is used to track which dependencies your project needs in case you need to re-install them, such as when you share your project with others. 

### Using installed packages

Now that Requests is installed you can create a simple `main.py` file to use it. Then you can run this script using `pipenv run`:

```
$ pipenv run python main.py
```

Using `$ pipenv run` ensures that your installed packages are available to your script. It’s also possible to spawn a new shell that ensures all commands have access to your installed packages with `$ pipenv shell`.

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
