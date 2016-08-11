# Tips and Tricks

This page is meant to collect tips and tricks to improve your LaTeX work-flow. *Feel free to add you own tips.*

## Change environment and restore selection

LaTeXTools adds a function to change the current environment bound to the keybinding `C-l, C-Shift-n`. This sets the selection to the surrounding environment, but you can not restore the cursor position.

If you additionally install [MultiEditUtils](https://github.com/philippotto/Sublime-MultiEditUtils) and [ChainOfCommand](https://github.com/jisaacks/ChainOfCommand) you can add the following to your keymap (adapt keys for OSX). Then you can press `C-l, C-Shift-n` to change the environment. Afterwards just press escape and the previous selection will be restored.

![Demonstration](img/change_environment_demo.gif)

``` js
    {
        "keys": ["ctrl+l", "ctrl+shift+n"],
        "command": "chain",
        "args": {
            "commands": [
                ["toggle_setting", {"setting": "custom_change_env"}],
                ["selection_fields", {"mode": "add"}],
                ["latex_change_environment"],
            ]
        },
        "context":
        [
            { "key": "selector", "operator": "equal", "operand": "text.tex.latex"}
        ]
    },

    {
        "keys": ["escape"],
        "command": "chain",
        "args": {
            "commands": [
                ["toggle_setting", {"setting": "custom_change_env"}],
                ["selection_fields", {"mode": "pop", "only_other": true}]
            ]
        },
        "context":
        [
            { "key": "setting.custom_change_env" },
            { "key": "auto_complete_visible", "operator": "equal", "operand": false }
        ]
    },
```
