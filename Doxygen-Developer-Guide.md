# Install

https://www.doxygen.nl/manual/install.html
https://graphviz.org/ 

- doxygen; doxygen-1.16.1-setup.exe
- graphviz; windows_10_cmake_Release_graphviz-install-14.1.2-win64.exe

# Doxyfile Config
To enable pretty graph pictures:
- `HAVE_DOT               = YES`
- `DOT_PATH               = "C:\Program Files\Graphviz\bin"`

For single-file windows help, `*.chm` docs, tell Doxygen to generate the `*.hhp`, `*.hhk` and `*.hhc`
- `GENERATE_HTMLHELP      = YES`

- Provide a few template Doxyfiles for various Mixxx formats, that devs can use and tweak for their local Doxygen outputs

# Visual Studio (for Integration into the IDE)
## Visual Studio 2022 Config
- Tools->External Tools
- Title: `doxygen`
- Command: `C:\Program Files\doxygen\bin\doxygen.exe`
- Arguments: `$(SolutionDir)Doxyfile`
- Initial Directory: `$(SolutionDir)`
- Use output window: `tick, yes`

## Running and Output
- Tools->Doxygen
- It takes a few minutes, perhaps up to 30 minutes on a slower computer for doxygen to read all the codebase the first time
- In the output window, for doxygen (same dropdown as you would select and see cmake or build output; select doxygen instead) you'll see:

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
TODO: What are these misses? Whats the impact?

The `WARNING` messages can be removed by updating the Doxyfile. This introduces many changes in the capitalization in the file, and some properties removed/added; so it's recommended to commit separately from intended changes to the Doxyfile settings.
`C:\msys64\home\tuuli\mixxx> doxygen -u`

# Output
## HTML
`/repo folder/mixxx/doxygen/html/index.html` ie beside your usual `/repo folder/mixxx/build` folder

## Windows Help File

https://learn.microsoft.com/en-us/previous-versions/windows/desktop/htmlhelp/compile-a-help-project

Creates a compiled HTML Help File, `*.chm` format. Currently this file including graph images is 19MB and contains all the information and links as the 96 MB HTML folder.
- Enable `GENERATE_HTMLHELP      = YES` and run doxygen
- Open HTML Help Workshop
- File->Compile and select the generated `*.hhp` file in `mixxx\doxygen\html\index.hhp`

<img width="780" height="372" alt="image" src="https://github.com/user-attachments/assets/4b53a17d-03a0-4bd6-8637-e48f79deb353" />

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

# Documenting for Doxygen
- Mixxx doxygen style guide
- We should probably be opinionated in how doxygen comments are used in Mixxx, theres some options https://www.doxygen.nl/manual/docblocks.html
- We should also probably be opinionated about PRs for adding Doxygen comments for documentation; PRs for code cleanup are generally only encouraged if the PR is already touching that code/file.
- There is the ability to configure a lot of output, such as which classes do or do not provide class inheritance diagrams. Since these can be configured globally with the Doxyfile, or based on tags inside the codebase that are edited in code comments, a vision for how to handle this when devs might have competing goals in their local Doxygen outputs would be good. The basic `\param` and `\brief` tags will be universal, but commands like `\hideenumvalues` might conflict, if it is placed inline in the code for an enum.
- Visual Studio has this extension to generate Doxygen format-templates when typing `/**` or `/*!` https://marketplace.visualstudio.com/items?itemName=FinnGegenmantel.doxygenComments

# References and Examples

- Mixxx's Github wiki https://github.com/mixxxdj/mixxx/wiki/Developer-Guide
- Mixxx's style guide https://github.com/mixxxdj/mixxx/wiki/Coding-Guidelines
- Mixxx's manual https://manual.mixxx.org/2.5/en/
- DeepWiki, which has been noted to hallucinate https://deepwiki.com/mixxxdj/mixxx/1-overview
- Another project's web-hosted Doxygen documentation and user manual: https://tttapa.github.io/Control-Surface/Doxygen/inherits.html
