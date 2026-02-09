# Documenting Mixxx Code, for Doxygen
- TODO: Mixxx doxygen style guide. We should probably be opinionated in:
1. Doxygen comment style. Theres some options https://www.doxygen.nl/manual/docblocks.html. Currently `///` style is adopted in the majority of files using Doxygen.
2. `*.cpp` or `*.h` or both?
3. External image files; where in the folder structure should these be supplied for docs, and when is this a worthwhile exercise to supply?

## When and What To Document
1. We should be opinionated about PRs for adding Doxygen comments for documentation; PRs for code cleanup are generally only encouraged if the PR is already touching that code/file. Should the same apply here?
2. The audience for Doxygen comments are other developers of various skill level. Doxygen is not used to document for end users (DJs), instead the Mixxx Manual should be used.
3. TODO?? What else do we want to say for devs to refer to?

## Updating Doxyfile Configuration Options and inline Commands
- There is the ability to configure a lot of output, such as which classes do or do not provide class inheritance diagrams. Since these can be configured globally with the Doxyfile, or based on tags inside the codebase that are edited in code comments, a vision for how to handle this when devs might have competing goals in their local Doxygen outputs would be good. The basic `\param` and `\brief` tags will be universal, but commands like `\hideenumvalues` might conflict, if it is placed inline in the code for an enum. More information on available inline Doxygen comment commands is here: https://www.doxygen.nl/manual/commands.html
- This would especially apply to Commands to exclude diagrams and documentation, such as `\hidecallgraph` which overrides the Configuration `CALL_GRAPH` https://www.doxygen.nl/manual/commands.html#cmdhidecallgraph
- I suspect the best way to handle developer preferences is to encourage devs to customize their Doxyfile configuration, but leave inline commands generic / communal. This should keep the coded inline documentation useful for everyone. https://www.doxygen.nl/manual/config.html Perhaps the use of Doxygen's advanced logic commands would be acceptable, but this might clutter the codebase.

## Examples

src/track/steminfoimporter.cpp
src/util/borrowable_ptr.h

The following source files, at time of writing, are an example of exemplary Doxygen comments in Mixxx:
* TODO: make or find a perfect example :)


# Installation Guide

https://www.doxygen.nl/manual/install.html

https://graphviz.org/ 

- Install Doxygen (for example, doxygen-1.16.1-setup.exe)
- Install Graphviz (for example, windows_10_cmake_Release_graphviz-install-14.1.2-win64.exe)

# Doxyfile Configuration
Doxygen uses configuration files and commands to generate documentation.
`/repo folder/mixxx/Doxyfile` contains the configuration settings. Commands are written directly into the source files.

To enable graph picture generation using Graphviz, the Doxyfile configuration options must be set as:
- `HAVE_DOT               = YES`
- `DOT_PATH               = "C:\Program Files\Graphviz\bin"` (note: if Graphviz is in the PATH, this path is not needed)

For generating single-file windows help `*.chm` docs, tell Doxygen to generate the `*.hhp`, `*.hhk` and `*.hhc` with:
- `GENERATE_HTMLHELP      = YES`

TODO: Provide a few template Doxyfiles for various Mixxx formats, that devs can use and tweak for their local Doxygen outputs

# Generating
It takes a few minutes, perhaps up to 30 minutes on a slower computer for doxygen to read all the codebase the first time.

<details>
<summary>Output and warnings from running Doxygen</summary>

```
warning: Tag 'OUTPUT_TEXT_DIRECTION' at line 102 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'TCL_SUBST' at line 270 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'COLS_IN_ALPHA_INDEX' at line 1133 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'HTML_TIMESTAMP' at line 1269 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'FORMULA_TRANSPARENT' at line 1561 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'LATEX_SOURCE_CODE' at line 1869 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'LATEX_TIMESTAMP' at line 1885 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'RTF_SOURCE_CODE' at line 1959 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'DOCBOOK_PROGRAMLISTING' at line 2064 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'CLASS_DIAGRAMS' at line 2251 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'DOT_FONTNAME' at line 2293 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'DOT_FONTSIZE' at line 2300 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
warning: Tag 'DOT_TRANSPARENT' at line 2524 of file 'C:\msys64\home\tuuli\mixxx\Doxyfile' has become obsolete.
         To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
Doxygen version used: 1.16.1 (669aeeefca743c148e2d935b3d3c69535c7491e6)
Searching for include files...
Searching for example files...
Searching for images...
Searching for dot files...
<......>
```
and eventually...
```
<......>
Generating dependency graph for directory src/widget
Generating dependency graph for directory src/waveform/widgets
Generating index page...
Generating page index...
Generating topic index...
Generating module index...
Generating module member index...
Generating namespace index...
Generating namespace member index...
Generating concept index...
Generating annotated compound index...
Generating alphabetical compound index...
Generating hierarchical class index...
Generating graphical class hierarchy...
Generating member index...
Generating file index...
Generating file member index...
Generating example index...
finalizing index lists...
writing tag file...
Running plantuml with JAVA...
Running dot...
type lookup cache used 13485/65536 hits=76463 misses=16767
symbol lookup cache used 50889/65536 hits=202705 misses=50889
finished...
```

</details>

The type lookup cache and symbol lookup cache report indicates if additional cache size might be beneficial to Doxygen running faster, at the expense of more memory usage. 

The `WARNING` messages can be removed by updating the Doxyfile. This introduces many changes in the capitalization in the file, and some properties removed/added; so it's recommended to commit separately from intended changes to the Doxyfile settings.
`C:\msys64\home\tuuli\mixxx> doxygen -u`
Comments inside the Doxyfile are generally overwritten in an update. Using two `##` symbols instead of one `#` for a comment will preserve the comment when the Doxyfile is updated, otherwise comments will be removed / updated in an update (TODO: Test this)

`C:\msys64\home\tuuli\mixxx> doxygen -u`

<details>
<summary>Output and warnings from updating the Doxyfile</summary>

```
warning: Tag 'OUTPUT_TEXT_DIRECTION' at line 102 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'TCL_SUBST' at line 270 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'COLS_IN_ALPHA_INDEX' at line 1133 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'HTML_TIMESTAMP' at line 1269 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'FORMULA_TRANSPARENT' at line 1561 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'LATEX_SOURCE_CODE' at line 1869 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'LATEX_TIMESTAMP' at line 1885 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'RTF_SOURCE_CODE' at line 1959 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'DOCBOOK_PROGRAMLISTING' at line 2064 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'CLASS_DIAGRAMS' at line 2251 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'DOT_FONTNAME' at line 2293 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'DOT_FONTSIZE' at line 2300 of file 'Doxyfile' has become obsolete.
         This tag has been removed.
warning: Tag 'DOT_TRANSPARENT' at line 2524 of file 'Doxyfile' has become obsolete.
         This tag has been removed.


Configuration file 'Doxyfile' updated.
```

</details>


## Command Line
Run `doxygen Doxyfile` from the repos root folder.
For example: `C:\msys64\home\tuuli\mixxx> doxygen Doxyfile`
Status messages will be in the command line.

## Visual Studio (for Integration into the IDE)
VS2022 supports adding external tools such as Doxygen, and making them available inside VS2022. Once configured they can be run from the Tools menu, and the output will be visible in the Output dialog.

### Visual Studio 2022 Config
- Tools->External Tools->Add
- Title: `doxygen`
- Command: `C:\Program Files\doxygen\bin\doxygen.exe`
- Arguments: `$(SolutionDir)Doxyfile`
- Initial Directory: `$(SolutionDir)`
- Use output window: `tick, yes`

### Running and Output
- Tools->Doxygen
- In the output window, for doxygen (same dropdown as you would select and see cmake or build output; select doxygen instead) you'll see the same CLI output.

# Viewing Documentation Output
## HTML
To view as local HTML, navigate to `/repo folder/mixxx/doxygen/html/index.html` ie beside your usual `/repo folder/mixxx/build` folder in a web browser.

## Windows Help File
To view as Windows Help File format, once Doxygen has run, you must then use Windows HTML Help Workshop to compile the output into a single file.

https://learn.microsoft.com/en-us/previous-versions/windows/desktop/htmlhelp/compile-a-help-project

Creates a compiled HTML Help File, `*.chm` format. Currently this file including graph images is 19MB and contains all the information and links as the 96 MB HTML folder.
- Enable `GENERATE_HTMLHELP      = YES` and run doxygen
- Open HTML Help Workshop
- File->Compile and select the generated `*.hhp` file in `mixxx\doxygen\html\index.hhp`

<img width="780" height="372" alt="Windows Help" src="https://github.com/user-attachments/assets/4b53a17d-03a0-4bd6-8637-e48f79deb353" />

```
Microsoft HTML Help Compiler 4.74.8702

Compiling c:\msys64\home\tuuli\mixxx\doxygen\html\index.chm

Compile time: 0 minutes, 38 seconds
4,564	Topics
154,216	Local links
3	Internet links
0	Graphics

Created c:\msys64\home\tuuli\mixxx\doxygen\html\index.chm, 19,174,506 bytes
Compression decreased file by 47,429,941 bytes.
```
- Open `mixxx\doxygen\html\index.chm` to view the docs

# References and Examples

- Doxygen FAQ and manual https://www.doxygen.nl/manual/faq.html
- Mixxx's Github wiki https://github.com/mixxxdj/mixxx/wiki/Developer-Guide
- Mixxx's style guide https://github.com/mixxxdj/mixxx/wiki/Coding-Guidelines
- Mixxx's manual https://manual.mixxx.org/2.5/en/
- DeepWiki for Mixxx https://deepwiki.com/mixxxdj/mixxx/1-overview this is AI generated and has been noted to hallucinate 
- Another project's web-hosted Doxygen documentation and user manual Control-Surface https://tttapa.github.io/Control-Surface/Doxygen/inherits.html 
- Stanford's SLAC group's guide to using Doxygen https://www.slac.stanford.edu/exp/glast/wb/prod/pages/advanced_doxygen/usingDoxygen.htm and Coding Practices https://www.slac.stanford.edu/exp/glast/wb/prod/pages/softwareInfrastructure/codeRecommendations_v0r7.pdf

## Tools for Documenting
- Visual Studio has this extension to generate Doxygen format-templates when typing `/**` or `/*!` https://marketplace.visualstudio.com/items?itemName=FinnGegenmantel.doxygenComments
 
