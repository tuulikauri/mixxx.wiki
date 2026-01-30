# Install
- doxygen; doxygen-1.16.1-setup.exe
- graphviz; windows_10_cmake_Release_graphviz-install-14.1.2-win64.exe
# Doxyfile Config
To enable pretty graph pictures:
- `HAVE_DOT               = YES`
- `DOT_PATH               = "C:\Program Files\Graphviz\bin"`
# Visual Studio
## Visual Studio Config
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

# Output
`/repo folder/mixxx/doxygen/html/index.html` ie beside your usual `/repo folder/mixxx/build` folder

# Documenting for Doxygen
- Mixxx doxygen style guide