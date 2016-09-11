# Biber Support

[`biber`](http://biblatex-biber.sourceforge.net/) is a program designed to replace `bibtex` when working with [`biblatex`](https://www.ctan.org/pkg/biblatex). If you do not specify a `backend` option when using `biblatex`, it will default to using `biber`. `biber` is invoked by the LaTeXTools builder to process your `bib` file into data LaTeX can use directly.

For the most part, `biber` is supported and should work out of the box. This is because `latexmk` does a good job of detecting when `biber` (as opposed to `bibtex`) needs to be run and running it. Unfortunately, there is one major scenario where `biber` support is a little more rocky: when using MiKTeX. By default, when using MiKTeX, LaTeXTools will run MiKTeX's compiler driver, [`texify`](http://docs.miktex.org/manual/texifying.html). `texify`, though offering intelligent handling of a number of different scenarios, doesn't know about `biber` or make any attempt to run `biber` unless explicitly told to [via the `%BIBTEX%` environment variable](http://docs.miktex.org/manual/texify.html). Fortunately, there are a range of ways available to work around this.

## Solutions

Here's a run-down of the various ways that `biber` can be used with LaTeXTools on Windows.

### Use the `basic` builder

In [v3.8.0](https://github.com/SublimeText/LaTeXTools/releases/tag/v3.8.0), a `basic` builder was added that is similar to the `simple` builder, but natively supports `biber`. You can use this builder by changing your `builder` setting to `basic`. This is probably the simplest way to add support for `biber` on MiKTeX, but note that it is not as feature-rich as `latexmk` and lacks `texify`'s support for `makeindex`.

### Install `latexmk` and use the traditional builder

As stated above, unlike `texify`, `latexmk` knows about `biber` and will execute `biber` when it finds the appropriate output in the log file. Although `latexmk` is not installed as part of the default MiKTeX suite, it is available as a package and can be installed in the usual ways either using [`mpm --install`](http://docs.miktex.org/2.9/manual/mpm.html) from the command prompt or using [the package manager](http://docs.miktex.org/2.9/manual/pkgmgt.html).

After installing `latexmk`, you will need to "fool" LaTeXTools into using it by changing the `distro` setting in your **LaTeXTools.sublime-settings** file. To do this, find the `"windows"` section and then the `"distro"` key underneath it. Change the value of this from `"miktex"` (or `""`) to `"texlive"`. Now, the traditional builder will run using `latexmk` instead of `texify` and `biber` should be run automatically. Note that this should not have any adverse effects on MiKTeX-specific features like installing packages on-the-fly.

### Running MiKTeX using the `%BIBTEX%` environment variable

As noted above, `texify` can be made to work with `biber` by setting or changing the value of the `%BIBTEX%` environment variable to `biber` (the default value is `bibtex`). There are two possible approaches to doing this.

#### LaTeXTools Solution

LaTeXTools supports setting custom environment variables for the build environment via the settings. To do this, open your **LaTeXTools.sublime-settings** file and find the `"builder_settings"` key. In this block, find the `"windows"` key. Under the `"windows"` key create a new dictionary entry called `"env"` with one key, `"BIBTEX": "biber"` and save your file. It should look something like this:

```json
"builder_settings" : {
    "windows" : {
        "env": {
            "BIBTEX": "biber"
        }
    },
},
```

Alternatively, if you only want to run `biber` in one specific project, you could copy the above block into your `"settings"` block in your project file.

#### Setting a system-wide environment variable

If you really want to, you can set the `%BIBTEX%` environment variable system-wide. [This superuser.com](http://superuser.com/a/284351) answer has a good rundown of the ways to set environment variables on Windows versions up to 7 and [this question](http://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10) has a run-down of the variety of ways this can be done on 8 & 10. Basically, you need to create a new variable called `BIBTEX` with the value `biber`.

### Use the script builder

The [script builder](https://github.com/SublimeText/LaTeXTools/blob/master/README.markdown#script-builder) included from [v3.6.2](https://github.com/SublimeText/LaTeXTools/tree/v3.6.2) can be used to run `biber` (and virtually any other commands that might be relevant to your build; see the documentation in the README for a run-down of how to use it).

Normally, when using the script builder, you'll define the script in the project file settings, but if you don't use [Sublime Text's project feature](http://docs.sublimetext.info/en/latest/file_management/file_management.html#projects) you can also change the relevant settings in your **LaTeXTools.sublime-settings** file. We simply don't recommend this configuration. In the `"settings"` section of your project file add the following lines:

```json
"builder": "script"
"builder_settings": {
    "windows": {
        "script_commands": [
            "pdflatex -synctex=1 -interaction=nonstopmode",
            "biber",
            "pdflatex -synctex=1 -interaction=nonstopmode",
            "pdflatex -synctex=1 -interaction=nonstopmode"
        ]
    }
}
```

This will setup the script builder to run the standard `pdflatex` -> `biber` -> `pdflatex` -> `pdflatex` sequence. Note, however, the script builder (unlike `texify` and `latexmk`) is quite naive. It will just try to execute the series of commands you give it, regardless of the outcome of the previous step.

### Using a custom builder

This is a relatively advanced topic, but it is possible to make a custom builder that runs the `pdflatex` -> `biber` -> `pdflatex` -> `pdflatex` sequence (or whatever else you might want to do). There is some documentation on the custom builder system [on another wiki page](https://github.com/SublimeText/LaTeXTools/wiki/Custom-Builders), which includes [one sample builder](https://github.com/SublimeText/LaTeXTools/wiki/Custom-Builders#allowing-the-user-to-set-options), intended to demonstrate using user settings, but which supports switching between using BibTeX and Biber.