Given you have properly [installed](Installation) `openLilyLib` you initialize the use of any library with

```lilypond
\include "openlilylib"
```

This alone will already extend your available LilyPond syntax by a number of items discussed in [[Common Functionality]]. Once you have first activated the use of `openLilyLib` you can load any library or module from a library through one of

```lilypond
\loadModule "library"
\loadModule "library/path/to/module"
\loadModule "library/path/to/module/individual-tool.ily"
```

This will load the respective module if it hasn't been already loaded (for example from within another library function). It is up to the library maintainers to provide one or the other access method to their
library, and you'll have to look it up in the individual library's documentation.

### Unified Configuration

Libraries in `openLilyLib` share a common configuration infrastructure. That is, there is a global objects where options for all loaded libraries are stored. `openLilyLib` provides two commands to set and retrieve option values:

```lilypond
\setOllOption <library.path.to.option> <value>
\getOllOption <library.path.to.option>

% Examples
\setOllOption test.options.one "Hello"
\getOllOption test.options.one
```

Which options are available and what kind of values they expect is up to the library maintainers and should be
documented in each library's reference. As an end-user you will probably only need to `\set` options to
override the default values provided by the library. Options are stored as a tree and are referenced in
LilyPond's dot-list notation, with the first element being the library name. Libraries can use flat or
hierarchical structures to manage their options. As values any Scheme value can be stored, but as said it is
up to the library to make use of any values.

Only options can be set or retrieved that are explicitly registered by the library, so using the commands with
non-existent paths will issue a console/log warning.

### Basic Interface for Library Writers

Each library lives in the repository's `/ly` directory and the top-level directory name corresponds to the
library name.

#### Library Initialization

A library can have a file `__init__.ly` inside its main directory. If present this file is read before 
*for the first time*  any module from within the library is loaded. So you can use that file for setting up 
any common infrastructure, for example to initialize shared variables.

#### Configuration Management

It is strongly recommended that libraries use configuration variables to control their behaviour (if any kind of behaviour control is appropriate for the library). For this `openLilyLib` provides a unified infrastructure as already described above. A library can maintain any number of (nested) options that are centrally managed through `openLilyLib`. To make options known to the system (and accessible to the user) use the command in the library's `__init__.ily` file:

```lilypond
\registerOllOption <library.path.to.option> <default>
% Example
\registerOllOption test.my.option "Hello"
\registerOllOption test.my.other-option #f
```

Options specified this way can be retrieved with `\getOllOption` as described above, and the user can use `\setOllOption` to configure the library's behaviour in concrete projects.

Options can have any kind of Scheme value, which also includes (nested) lists or even music expressions (for example key or time signatures or markup). It is up to the library maintainers to make use of that variety, but may we will provide extended functionality to manage complex options in the future.

#### Directory Structure

Generally we suggest libraries to have flat directory structures, that is usually all files should live
within the root directory of the library. A hierarchical representation is set up through the metadata
and tags in particular. However it is of course possible to use subdirectories to group functionality that
belongs together.

#### Loading Modules and Individual Units

Any directory (and this includes the library's root directory) can contain a `__main__.ily` file which represents the directory as a *module*. Loading that file is considered loading that module, and the file should behave accordingly and load the whole module. The main files are not loaded directly but by passing the containing directory name as the argument to `\loadModule`. If there is a library `test` containing a `sub` directory containing a `__main__.ily` file then `\loadModule "test/sub"` will load `__main__.ily` from within `test`. If you want users to be able to load the library as a whole write the appropriate code in `test/__main__.ily`.