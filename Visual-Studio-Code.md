# How to set PYTHONPATH

Neeeds to be set in multiple places unfortunately.

In repo root create `.env` file and set:

```
PYTHONPATH="/home/username/dev/repo/src/util/"
```

In vscode's `settings.json` set:

```json
    "python.autoComplete.extraPaths": [
        "/home/username/dev/repo/src/util/"
    ],
    "python.analysis.extraPaths": [
        "/home/username/dev/repo/src/util/"
    ]
```

Links:

* https://stackoverflow.com/a/62581540/10254742
* https://code.visualstudio.com/docs/python/environments

# Code-Linting/Formatting

* [use black, mypy, and pylint](https://lynn-kwong.medium.com/use-black-mypy-and-pylint-to-make-your-python-code-more-professional-b594512f4362?utm_source=pocket_mylist)
* `CTRL`+`SHIFT`+`F` to run black (`“python.formatting.provider”: “black”` needs to be set) 
* Add `--disable=C` to pylint args to disable all 'Convention' (Information) messages

# Extensions

* Python
* Remote - SSH
* Pylance
* GitLens
* LaTeX Workshop

# Settings

* cycle through co-pilot suggestions: check `editor.action.inlineSuggest.showNext` and `editor.action.inlineSuggest.showPrevious` key bindings (Preferences -> Keyboard Shortcuts)
* disable minimap: `Editor → Minimap`
* do not open last project when VSCode is opened: `Window → Restore Windows: none` - also see https://stackoverflow.com/a/36797180/271118
* trim trailing whitespace: `Text Editor → Files → Trim Trailing whitespace`
* debug all code - not just your own: `Extensions → Python → Debug Just My Code`
* inspect git diff for Jupyter Notebooks: disable automatic opening behavior using the `python.dataScience.useNotebookEditor` setting (https://github.com/microsoft/vscode/issues/88685)  
![](https://user-images.githubusercontent.com/22350/72789872-c89e3980-3c34-11ea-9dee-ee6541b6d330.png)
* Enable MyPy: `python.linting.mypyEnabled : true`

# Auto Completion and Docstring

Speed up IntelliSense: `"python.analysis.cachingLevel": "Library"` (https://github.com/microsoft/python-language-server/issues/1871)

* `Ctrl`+`Shift`+`Enter` shows full documentation
* Mouse hover on method shows full documentation
* In Jupyter NBs: place "?" at end of method and run cell to show full documentation, e.g. `np.random.randint?`
* `Ctrl` + `Space` show suggestions

# Tips and tricks

* Multi cursor editing: https://tahoeninjas.blog/2019/03/30/multi-cursor-editing-in-visual-studio-code/