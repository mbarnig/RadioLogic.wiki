# Source Code Editors
A source-code editor is a text editor program designed specifically for editing source code of computer programs. It may be a standalone application or it may be built into an integrated development environment (IDE) or web browser. Source-code editors have features specifically designed to simplify and speed up typing of source code, such as syntax highlighting, indentation, autocomplete and brace matching functionality. These editors also provide a convenient way to run a compiler, interpreter, debugger, or other program relevant for the software-development process.

I use the following editors :

* [Notepad++](https://en.wikipedia.org/wiki/Notepad%2B%2B)
* [GNU nano](https://en.wikipedia.org/wiki/GNU_nano)
* [ATOM](https://en.wikipedia.org/wiki/Atom_(text_editor))
* [Jupyter](https://en.wikipedia.org/wiki/Project_Jupyter)

## Notepad++
[Notepad++](https://notepad-plus-plus.org/) is a free source code editor that supports several languages. It's only available for Windows and governed by a GPL License. The project started in September 2003. My current version is [Free Uyghur v7.8.2](https://notepad-plus-plus.org/news/v782-free-uyghur-edition/), released on December 5, 2019. The author is the french senior software engineer [Don HO](https://www.linkedin.com/in/donho2048/).

I use Notepad++ mainly for quick and small projects.

![notepad](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/notepad.jpg)

## GNU nano
[GNU nano](https://www.nano-editor.org/) is a text editor for Unix-like computing systems or operating environments using a command line interface. It emulates the Pico text editor and is licensed under the GPL License. Released as free software by [Chris Allegretta](https://www.asty.org/about-contact/) in 1999, nano became part of the GNU Project in 2001.

My current version is GNU nano 4.6, released on November 29, 2019.

I use Nano as embedded code editor in my Docker container projects.

![nano-editor](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/nano-editor.jpg)

## ATOM
[Atom](https://atom.io/) is a free and open-source text and source code editor for macOS, Linux, and Microsoft Windows with support for plug-ins written in Node.js, and embedded Git Control, developed by GitHub. It's called "A hackable text editor for the 21st Century". Most of the extending packages have free software licenses and are community-built and maintained.

Atom was released from beta, as version 1.0, on 25 June 2015. When Atom first came out, it was novel in that it was built on web technologies and therefore pretty flexible and exciting for folks who worked in those technologies. Like most other configurable text editors, Atom enables users to install third-party packages and themes to customize the features and looks of the editor. Packages can be installed, managed and published via Atom's package manager apm.

My current version is v1.42.0, relased on December 16, 2019.

I use ATOM for my large projects on different platforms, mainly for writing `Markdown` texts.

![atom-editor](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/atom-editor.jpg)

### Markdown
[Markdown](https://en.wikipedia.org/wiki/Markdown) is a lightweight markup language with plain text formatting syntax. [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) created the Markdown language in 2004 in collaboration with [Aaron Swartz](https://en.wikipedia.org/wiki/Aaron_Swartz) on the syntax. Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor.

In 2017, GitHub released a formal specification of their own [GitHub Flavored Markdown](https://github.github.com/gfm/) (GFM).

Here are some syntax examples:

* Titles: tags `# , ## , ### , ####` before text
* Bullet list: tag `*` before text
* Numbered list: tag `1. , 2. , ...` before text
* Italic: `*text*`
* Bold: `**text**`
* Links: `[text](url)`
* Images: `![text](path or url)`
* Code inline: has `back-ticks around` it
* Code block: is fenced by lines with three back-ticks ``` and code language name
* Example: language c++
```cpp
#include <Plugins/Samples/Common/OrthancPluginCppWrapper.h>
#include <Core/SystemToolbox.h>
#include <Core/Toolbox.h>
```

## Jupyter
[Jupyter](https://jupyter.org/) is a spin-off of [IPython](https://en.wikipedia.org/wiki/IPython) (interactive Python), started in 2001 by [Fernando Pérez](https://en.wikipedia.org/wiki/Fernando_P%C3%A9rez_(software_developer)). He received in 2013 the [Free Software Award](https://en.wikipedia.org/wiki/FSF_Free_Software_Awards) from the Free Software Foundation and in 2018 the [ACM Software System Award](https://en.wikipedia.org/wiki/ACM_Software_System_Award) for his work on Project Jupyter.

Jupyter was presented in 2014 by Fernando Perez. The name refers to the three core programming languages initially supported by Jupyter, [Julia](https://en.wikipedia.org/wiki/Julia_(programming_language)), [Python](https://en.wikipedia.org/wiki/Python_(programming_language)) and [R](https://en.wikipedia.org/wiki/R_(programming_language)).

In mid 2017 version 0.0.1 of [Xeus-Cling](https://readthedocs.org/projects/xeus-cling/downloads/pdf/latest/) a C++ kernel for Jupyter was released. The current release of this kernel is 0.8.1, the current version of Jupyter core is 4.6.1.

Programming code in Jupyter is interactively executed in [Notebooks](https://en.wikipedia.org/wiki/Notebook_interface), a web-based interactive computational environment.

I started my first trials with Jupyter end 2019.

### Jupyter Notebook
The name [Notebook in the Jupyter environement](https://realpython.com/jupyter-notebook-introduction/) is a homage to Galileo's notebooks recording the discovery of the moons of Jupiter.

A [Jupyter Notebook](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html) document is a JSON document, following a versioned schema, and containing an ordered list of input/output cells which can contain code, text (using Markdown), mathematics, plots and rich media, usually ending with the ".ipynb" extension. In 2015, GitHub and the Jupyter Project announced native rendering of Jupyter notebooks file format (.ipynb files) on the GitHub platform.

A [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/) can be converted to a number of open standard output formats (HTML, presentation slides, LaTeX, PDF, ReStructuredText, Markdown, Python) through `Download As` in the web interface via the [nbconvert library](https://nbconvert.readthedocs.io/en/latest/). To simplify visualisation of Jupyter notebook documents on the web, the nbconvert library is provided as a service through [NbViewer](https://nbviewer.jupyter.org/) which can take a URL to any publicly available notebook document, convert it to HTML on the fly and display it to the user.

My first Jupyter Notebook, written early 2020, is based on Python and is related to a speech synthesis project for the luxembourgish language. I have not yet set up a C++ project in Jupyter Notebook.

![spacy](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/spacy.png)

### Jupyter Lab
[JupyterLab](https://jupyterlab.readthedocs.io/en/stable/getting_started/overview.html) is the next-generation user interface for Project Jupyter. It offers all the familiar building blocks of the classic Jupyter Notebook in a flexible and powerful user interface. The first stable release was announced on February 20, 2018.

## Links
* [Is there a future for the Atom editor?](https://dev.to/ben/is-there-a-future-for-the-atom-editor-5dno), by Ben Halpern
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet)
* [Interactive Workflows for C++ with Jupyter](https://blog.jupyter.org/interactive-workflows-for-c-with-jupyter-fe9b54227d92), by QuantStack
* [The IPython notebook: a historical retrospective](http://blog.fperez.org/2012/01/ipython-notebook-historical.html), by Fernado Pérez
* [Xeus-Cling: Run C++ code in Jupyter Notebook](https://www.learnopencv.com/xeus-cling-run-c-code-in-jupyter-notebook/), by Vishwesh Shrimali
