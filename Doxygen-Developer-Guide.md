This guide aims to orient Mixxx developers to Doxygen comments, encourage their inclusion in code, and for the adventurous or documentation-hungry, generate their own local Doxygen documentation.


# What is Doxygen?

Doxygen is an automatic documentation generator that generates linked documentation by reading and formatting the source code and appropriately formatted comments. It also automatically generates graphical inheritance diagrams for C++ classes. Doxygen output is currently not planned to be hosted and publicly available anywhere. As such, it must be generated locally by developers wishing to use it. This also allows developers to customize their documentation to suit their purposes.

**Mapping editors:** Doxygen does not support `*.js` or `*.xml` by default. There might be workarounds (I'm seeing notes about parsers that generate C++like code from js) but it's more suited for documenting C++.

Example: https://www.doxygen.nl/manual/examples/diagrams/html/inherits.html 

Diagram documentation: https://www.doxygen.nl/manual/diagrams.html

Diagrams available:
* Class hierarchy diagram
* Inheritance diagram
* Collaboration diagram
* Dependency graph
* Call graph
* Caller graph
* Directory graph


# Documenting Mixxx Code, for Doxygen

- TODO: Mixxx doxygen style guide. We should probably be opinionated in:
1. Use C++ style comment blocks, using `///` style. 
This is adopted in the majority of Mixxx files using Doxygen and is the preferred comment stype for Mixxx. [other options](https://www.doxygen.nl/manual/docblocks.html)
2. Should documentation comments be supplied in `*.cpp` or `*.h` or both types of files?
3. External image files; where in the folder structure should these be supplied for docs, and when is this a worthwhile exercise to supply?


## When and What To Document

1. PRs for code cleanup are generally only endorsed if the PR is already touching that code/file. Should the same apply for adding Doxygen comments for documentation?
2. The audience for Doxygen comments are other developers of various skill level. Doxygen is not used to document for end users (DJs), instead the Mixxx Manual should be used.
3. TODO?? What else do we want to say for devs to refer to?


## Inline Commands

Doxygen includes inline commands within documentation comments. Developers should keep other users in mind and ensure that documentation matches what other developers expect to see, and especially that inline commands do not remove documentation.
1. Do not include inline commands that affect which/how documentation is generated in PRs (mainly, any `@hideXYZ` command such as `@hidecallgraph`)

Some other thoughts:
- There is the ability to configure a lot of output, such as which classes do or do not provide class inheritance diagrams. These can be configured globally with the Doxyfile, or based on tags inside the codebase that are edited in code comments, The basic `\param` and `\brief` tags will be universal, but commands like `\hideenumvalues` might conflict between devs, if it is placed inline in the code for an enum. More information on available inline Doxygen comment commands is here: https://www.doxygen.nl/manual/commands.html
- This would especially apply to Commands to exclude diagrams and documentation, such as `\hidecallgraph` which overrides the Configuration `CALL_GRAPH` https://www.doxygen.nl/manual/commands.html#cmdhidecallgraph
- I suspect the best way to handle developer preferences is to encourage devs to customize their Doxyfile configuration, but leave inline commands generic / communal. This should keep the coded inline documentation useful for everyone. https://www.doxygen.nl/manual/config.html Perhaps the use of Doxygen's advanced logic commands would be acceptable, but this might clutter the codebase.
- Could/should a pre-commit hook be added to remove these doxygen commands?


## Graphs and Diagrams

Enabling caller and call diagrams can be tricky. There might be a bug in the Doxyfile settings as @callergraph and @callgraph don't seem to make a difference to only produce these graphs for a few classes. [This stack overflow](https://stackoverflow.com/questions/24060934/doxygen-is-not-generating-call-graphs-for-most-methods-functions) post details some things to try.

[The doxygen manual](https://www.doxygen.nl/manual/diagrams.html) outlines various graphs.

You can also insert your own graphs. More details and sample Dot graph mock ups are on the [GraphViz website](https://graphviz.org/doc/info/lang.html)


## Mixxx Examples

src/track/steminfoimporter.cpp

src/util/borrowable_ptr.h

The following source files, at time of writing, are an example of exemplary Doxygen comments in Mixxx:
* TODO: make or find a perfect example of what we want devs to aim for :)

In the following example, `///` comments are picked up by Doxygen from the code. The `@param` tag tells Doxygen to generate parameter documentation for the item `compute` with the description as written.

```cpp
class ScopedTimer {
  public:
    /// Allows the timer to contain a format string which is only assembled
    /// when we're not in `--developer` mode.
    /// @param compute Flags to use for the Stat::ComputeFlags (can be omitted)
    /// @param key The format string as QStringLiteral to identify the timer
    /// @param args The arguments to pass to the format string
    template<typename T, typename... Ts>
    ScopedTimer(Stat::ComputeFlags compute, T&& key, Ts&&... args)
            : m_maybeTimer(std::nullopt) {
```
The above Doxygen documentation appears here `mixxx/doxygen/html/classScopedTimer.html` once generated by Doxygen.

<details>
<summary>Example Doxygen HTML Output (note: links wont work in this Wiki...)</summary>

<hr>
<div>
<div class="header">
  <div class="summary">
<a href="#pub-methods">Public Member Functions</a> |
<a href="classScopedTimer-members.html">List of all members</a>  </div>
  <div class="headertitle"><div class="title">ScopedTimer Class Reference</div></div>
</div><!--header-->
<div class="contents">
<table class="memberdecls">
<tbody><tr class="heading"><td colspan="2"><h3 id="header-pub-methods" class="groupheader"><a id="pub-methods" name="pub-methods"></a>
Public Member Functions</h3></td></tr>
<tr class="memitem:aef4c55b1eb4ac0abf2aeb177ecd154a1" id="r_aef4c55b1eb4ac0abf2aeb177ecd154a1"><td class="memTemplParams" colspan="2">template&lt;typename T, typename... Ts&gt; </td></tr>
<tr class="memitem:aef4c55b1eb4ac0abf2aeb177ecd154a1 template"><td class="memItemLeft">&nbsp;</td><td class="memItemRight"><a class="el" href="#aef4c55b1eb4ac0abf2aeb177ecd154a1">ScopedTimer</a> (Stat::ComputeFlags compute, T &amp;&amp;key, Ts &amp;&amp;... args)</td></tr>
<tr class="memitem:a4bf422598e124171757b9d0f5aa4ad6c" id="r_a4bf422598e124171757b9d0f5aa4ad6c"><td class="memTemplParams" colspan="2"><a id="a4bf422598e124171757b9d0f5aa4ad6c" name="a4bf422598e124171757b9d0f5aa4ad6c"></a>
template&lt;typename T, typename... Ts&gt; </td></tr>
<tr class="memitem:a4bf422598e124171757b9d0f5aa4ad6c template"><td class="memItemLeft">&nbsp;</td><td class="memItemRight"><b>ScopedTimer</b> (T &amp;&amp;key, Ts &amp;&amp;... args)</td></tr>
<tr class="memitem:a469da468e5deae1f16ab48d125bb7bff" id="r_a469da468e5deae1f16ab48d125bb7bff"><td class="memItemLeft"><a id="a469da468e5deae1f16ab48d125bb7bff" name="a469da468e5deae1f16ab48d125bb7bff"></a>
&nbsp;</td><td class="memItemRight"><b>ScopedTimer</b> (const <a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;)=delete</td></tr>
<tr class="memitem:aa16913f91e7339a7c665aa278c7ad37a" id="r_aa16913f91e7339a7c665aa278c7ad37a"><td class="memItemLeft"><a id="aa16913f91e7339a7c665aa278c7ad37a" name="aa16913f91e7339a7c665aa278c7ad37a"></a>
<a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;&nbsp;</td><td class="memItemRight"><b>operator=</b> (const <a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;)=delete</td></tr>
<tr class="memitem:ac30a5ea70c12a69659cf2f26517e625a" id="r_ac30a5ea70c12a69659cf2f26517e625a"><td class="memItemLeft"><a id="ac30a5ea70c12a69659cf2f26517e625a" name="ac30a5ea70c12a69659cf2f26517e625a"></a>
&nbsp;</td><td class="memItemRight"><b>ScopedTimer</b> (<a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;&amp;)=default</td></tr>
<tr class="memitem:a978d752de47657d5604590fa42f514f8" id="r_a978d752de47657d5604590fa42f514f8"><td class="memItemLeft"><a id="a978d752de47657d5604590fa42f514f8" name="a978d752de47657d5604590fa42f514f8"></a>
<a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;&nbsp;</td><td class="memItemRight"><b>operator=</b> (<a class="el" href="classScopedTimer.html">ScopedTimer</a> &amp;&amp;)=default</td></tr>
<tr class="memitem:a0724910f7f5ae8b5b3b8518ef74ee7df" id="r_a0724910f7f5ae8b5b3b8518ef74ee7df"><td class="memItemLeft"><a id="a0724910f7f5ae8b5b3b8518ef74ee7df" name="a0724910f7f5ae8b5b3b8518ef74ee7df"></a>
void&nbsp;</td><td class="memItemRight"><b>cancel</b> ()</td></tr>
</tbody></table>
<a name="doc-constructors" id="doc-constructors"></a><h3 id="header-doc-constructors" class="groupheader">Constructor &amp; Destructor Documentation</h3>
<a id="aef4c55b1eb4ac0abf2aeb177ecd154a1" name="aef4c55b1eb4ac0abf2aeb177ecd154a1"></a>
<h3 class="memtitle"><span class="permalink"><a href="#aef4c55b1eb4ac0abf2aeb177ecd154a1">◆&nbsp;</a></span>ScopedTimer()</h3>

<div class="memitem">
<div class="memproto">
<div class="memtemplate">
template&lt;typename T, typename... Ts&gt; </div>
<table class="mlabels">
  <tbody><tr>
  <td class="mlabels-left">
      <table class="memname">
        <tbody><tr>
          <td class="memname">ScopedTimer::ScopedTimer </td>
          <td>(</td>
          <td class="paramtype">Stat::ComputeFlags</td>          <td class="paramname"><span class="paramname"><em>compute</em></span>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">T &amp;&amp;</td>          <td class="paramname"><span class="paramname"><em>key</em></span>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">Ts &amp;&amp;...</td>          <td class="paramname"><span class="paramname"><em>args</em></span>&nbsp;)</td>
        </tr>
      </tbody></table>
  </td>
  <td class="mlabels-right">
<span class="mlabels"><span class="mlabel inline">inline</span></span>  </td>
  </tr>
</tbody></table>
</div><div class="memdoc">
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tbody><tr><td class="paramname">compute</td><td>Flags to use for the Stat::ComputeFlags (can be omitted) </td></tr>
    <tr><td class="paramname">key</td><td>The format string as QStringLiteral to identify the timer </td></tr>
    <tr><td class="paramname">args</td><td>The arguments to pass to the format string </td></tr>
  </tbody></table>
  </dd>
</dl>

</div>
</div>
The documentation for this class was generated from the following file:<ul>
<li>src/util/<a class="el" href="timer_8h_source.html">timer.h</a></li>
</ul>
</div><!-- contents -->
</div>
<hr>

</details>


# Installation Guide

Running Doxygen on the full codebase is the most useful. It will generate about 1GB of data, and take a few hours (though you can also select a small piece of the code to parse). Now that you know what you are embarking on...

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


## Updating Doxyfile Configuration Options

Editing Doxyfile options that change the dot graphs will trigger a large operation; when run on the full /src/ directory this might take three hours or more. Editing Doxyfile options that only change the HTML and parsing are much quicker (a few minutes), as Doxygen reuses the graphs already produced if they have not changed, and the output directory includes them already.

You can test Doxyfile on a few files by changing these options to select a smaller section of the code, and output the test to a different directory.
```
INPUT                  = src/
RECURSIVE              = YES
EXCLUDE                =
EXCLUDE_PATTERNS       = */test/*
OUTPUT_DIRECTORY       = doxygen/all
```


# Generating

If all the graphs are turned on, and Doxygen is run on the `/src/` directory, it takes a few hours for doxygen to process all the codebase the first time, and generates about 1GB and 90,000 files in the `OUTPUT_DIRECTORY`.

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


## QtHelp

Qt Help files are appealing because similar to Windows Help Files they are a compressed, self-contained (TODO:check) way to store documentation. This might assist in sharing between developers. However they dont seem to render SVG graphics. More info here: https://doc.qt.io/qt-6/qthelp-framework.html.

The steps are:
1. Doxygen->qhp (qt help project, holds instructions for all the linked files; generated if enabled in the Doxyfile)
1. qhp->[qhelpgenerator]->qch (qt compressed help, is a middle help artifact that cant be read yet..)
1. Make a qhcp following Qt's example with the qch file name. (qt help collection project, tells qhelpgenerator to include the help file in the collection)
1. qhcp->[qhelpgenerator]->qhc (qt help collection, the final file that can be opened by assistant)
1. qhc->[assistant] to view the files

`Install Qt Creator`
C:\Qt\6.10.2\msvc2022_64\bin holds the tools qhelpgenerator.exe and assistant.exe

`Enable qhg in the doxyfile and run Doxygen`

C:\msys64\home\tuuli\mixxx\doxygenSync\html>`qhelpgenerator DoxygenAsQtHelp.qhp`
```
Building up file structure...
Insert custom filters...
Insert help data for filter section (1 of 1)...
Insert files...
Insert contents...
Insert indices...
Documentation successfully generated.
```

C:\msys64\home\tuuli\mixxx\doxygenSync\html>`qhelpgenerator DoxygenAsQtHelp.qhcp`
```
Reading collection config file...
Creating collection file...
```

C:\msys64\home\tuuli\mixxx\doxygenSync\html>`assistant -collectionFile DoxygenAsQtHelp.qhc`

This opens the file and somewhat works, but there's no graph images because QLiteHtmlWidget does not render SVG images. Perhaps a custom help browser could be used.


## Windows Help File

To view as Windows Help File format, once Doxygen has run, you must then use Windows HTML Help Workshop to compile the output into a single file.

Windows HTML Help Workshop needs to first be installed; it is not officially supported or supplied anymore from Microsoft.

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

### Troubleshooting Windows Help File
When running doxygen repeatedly it can include links in `mixxx/doxygen/html/doxygen_crawl.html` and other places to files which do not exist. Possibly this is due to Doxygen not removing or not updating old files when settings are changed in the Doxyfile. These invalid links prevent Windows HTML Help Workshop from completing.
```
Compiling c:\msys64\home\tuuli\mixxx\doxygen\html\index.chm

HHC5013: Error: URL reference in the TOC cannot be resolved: "namespace_3globalScope_4.html#classFIFO".
HHC5013: Error: URL reference in the TOC cannot be resolved: "namespace_3globalScope_4.html#classFIFO".

The following files were not compiled:
```


# References and Examples

- Doxygen FAQ and manual https://www.doxygen.nl/manual/faq.html
- Mixxx's Github wiki https://github.com/mixxxdj/mixxx/wiki/Developer-Guide
- Mixxx's style guide https://github.com/mixxxdj/mixxx/wiki/Coding-Guidelines
- Mixxx's manual https://manual.mixxx.org/2.5/en/
- DeepWiki for Mixxx https://deepwiki.com/mixxxdj/mixxx/1-overview this is AI generated and has been noted to hallucinate 
- Another project's web-hosted Doxygen documentation and user manual Control-Surface https://tttapa.github.io/Control-Surface/Doxygen/inherits.html 
- Stanford's SLAC group's guide to using Doxygen https://www.slac.stanford.edu/exp/glast/wb/prod/pages/advanced_doxygen/usingDoxygen.htm and Coding Practices https://www.slac.stanford.edu/exp/glast/wb/prod/pages/softwareInfrastructure/codeRecommendations_v0r7.pdf
- Axom's Doxygen guidelines https://axom.readthedocs.io/en/develop/docs/sphinx/coding_guide/sec07_documentation.html#general-doxygen-usage


## Tools for Documenting

- Visual Studio has an extension to generate Doxygen format-templates when typing `///`; it automatically populates a basic block with @brief, @param <name>, @return commands when used above a function; and also includes a popup menu of potential command options when typing @. https://marketplace.visualstudio.com/items?itemName=FinnGegenmantel.doxygenComments
 
