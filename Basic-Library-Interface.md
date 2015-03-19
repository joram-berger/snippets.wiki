### Loading Libraries and Modules

Given you have properly [installed](Installation) `openLilyLib` you initialize the use of any library with

```lilypond
\include "openlilylib"
```

This alone will already extend your available LilyPond syntax by a number of items discussed in [[Common Functionality]]. Once you have first activated the use of `openLilyLib` you can load a library through one of

```lilypond
\useLibrary <library-name> % Library names are case-insensitive
\useLibrary \with {
  option-1 = value
  option-2 = value
}
<library-name>

% Example
\include "openlilylib"
\useLibrary GridLY
```

This will load the given library if it hasn't already been loaded (libraries and modules are kept track of
and only loaded once). Whether or not a given library supports options is up to the library maintainers and
can be looked up in the respective library's documentation.

Some libraries are self-contained units while others provide more control over using their contents by giving
access to their individual modules that can be loaded through one of

```lilypond
\useModule <library>.path.to.module
\useModule \with {
  option-1 = value
  option-2 = value
}
<library>.path.to.module

% Example:
\include "openlilylib"
\useLibrary ScholarLY
\useModule scholarly.annotate
```

Again, modules are loaded only once, and it is up to the library maintainers to provide options or not.

### Unified Configuration

Libraries in `openLilyLib` share a common configuration infrastructure based on three commands: `\registerOption`, `\setOption` and `getOption`. 

```lilypond
\registerOption <library.path.to.option> <default-value>
\setOption <library.path.to.option> <value>
\getOption <library.path.to.option>

% Examples
\setOption test.options.one "Hello"
\getOption test.options.one
```

End users will usually only use `\setOption` do configure the behaviour of a module by overriding the default
values provided by the library. Only options can be set that have been prepared through `\registerOption`,
trying to access an unknown option will result in a console warning.

Options are stored in a hierarchical tree and accessed using the dot-list notation shown above. Having
the library name as the root element is a convention but not enforced in any way.
Which options are available and what kind of values they expect is up to the library maintainers and should be
documented in each library's reference. 

```lilypond
% Examples:
\setOption scholarly.annotate.print ##t
\setOption comptools.page-breaks #'(20 37 52 66 83 91)
```

However, users can make use of that unified interface for storing arbitrary data they may use. For this
options can be created using `\registerOption path.to.option <initial-value>` and later modified or retrieved
using the `\get/\set` commands.  
For advanced usages (e.g. iterating over a set of related options) it is possible to use the helper commands
`\setChildOption` and `\getChildOption` that will be documented in the Contributor's Guide (**TODO**).


### Basic Interface for Library Writers

**TODO: All of the following should be moved to a dedicated Contributor's Guide. It was a bad idea
in the first draft to mix things up that way.**

Each library lives in the repository's `/ly` directory and the top-level directory name corresponds to the
library name.

#### Library Initialization

A library can have a file `__init__.ly` inside its main directory. If present this file is read before 
*for the first time*  any module from within the library is loaded. So you can use that file for setting up 
any common infrastructure, for example to initialize shared variables.

#### Configuration Management

It is strongly recommended that libraries use configuration variables to control their behaviour (if any kind of behaviour control is appropriate for the library). For this `openLilyLib` provides a unified infrastructure as already described above. A library can maintain any number of (nested) options that are centrally managed through `openLilyLib`. To make options known to the system (and accessible to the user) use the `\registerOption` command in the library's `__init__.ily` file:

```lilypond
\registerOption <library.path.to.option> <default>
% Example
\registerOption test.my.option "Hello"
\registerOption test.my.other-option #f
```

Options specified this way can be retrieved with `\getOption` as described above, and the user can use `\setOption` to configure the library's behaviour in concrete projects.

Options can have any kind of Scheme value, which also includes (nested) lists or even music expressions (for example key or time signatures or markup). It is up to the library maintainers to make use of that variety, but may we will provide extended functionality to manage complex options in the future.

#### Directory Structure

Generally we suggest libraries to have flat directory structures, that is usually all files should live
within the root directory of the library. A hierarchical representation is set up through the metadata
and tags in particular. However it is of course possible to use subdirectories to group functionality that
belongs together.

#### Loading Modules and Individual Units

Any directory (and this includes the library's root directory) can contain a `__main__.ily` file which represents the directory as a *module*. Loading that file is considered loading that module, and the file should behave accordingly and load the whole module. The main files are not loaded directly but by passing the containing directory name as the argument to `\loadModule`. If there is a library `test` containing a `sub` directory containing a `__main__.ily` file then `\loadModule "test/sub"` will load `__main__.ily` from within `test`. If you want users to be able to load the library as a whole write the appropriate code in `test/__main__.ily`.