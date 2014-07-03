One day this will become the intro page for the online reference of openlilylib.
For now we use this page to display/shape the new directory structure.

I think that the current way we organize the directory structure in the library won't scale well. We already have too many top-level directories, and particularly it's often not clear at all where new snippets should be placed.
So I think we should reconsider our structure. Specifically we should consider the perspective of the includable library: What would be a natural path to *include* a snippet in a document (or style sheet), not only how to find a snippet in the Github interface.

See the current directory structure (at least on `master`), followed by discussion of possible changes, and finally the draft for a new structure:

---

- custom-music-fonts
    - LilyJAZZ (not-working yet?)
    - smufl (at version 1.0!)
- debugging-layout  
  This is somewhat outdated and maybe conflicting with the Frescobaldi version (?)
    - some of the "layout control options"
    - original-breaks  
      (belongs to editorial-tools IMO)
- editorial-tools
    - auto-transpose
    - edition-engraver
    - git-commands
    - line-break-marks
    - merge-rests-engraver
- (fried-library-to-be-sorted)
- general-tools
    - includeHelper
    - lilypond-version-predicates
    - readComment
    - scheme-wrapper
- input-shorthands
    - articulations-not-aligned-with-notes
    - easy-custom-dynamics
    - easy-octaves
    - fuzzy-scale
    - ignore-collisions
    - optional-chord
    - sizeContext
    - vertical-spacing
    - (late-evaluation-of-variables.ly)
- meta  
  This should *not* be part of the includable library
- notation-snippets
    - adjust-horizontal-spacing
    - align-lyrics-on-vowels
    - aligning-first-lyric-syllables
    - alternating-time-signatures
    - blackmensural-notation
    - fill-line-evenly
    - guitar-string-bending
    - hairpin-with-text
    - interchangeable-metres
    - interval-brackets
    - lyric-syllable-magnetic-snap
    - manual-partcombine-for-vocal-parts
    - metricmod-function
    - overriding-stencils
    - scale-stencils
    - shaping-bezier-curves
- scheme-lib  
  (Is this intended to be included in end-user documents or only from inside snippets?)
- simple-examples
    - using-tie-configuration-property.ly
- specific-solutions
    - bracket-repeats
    - ismn
    - xelatex-markup-list
- stylesheets  
  Very little content so far
- templates
    - SATB-choir-on-2-or-4-staves
    - adjustable-centered-stanzas
    - lalily
    - predefined-instruments

---

The first change I suggest is to create new top-level directories:

- library  
  containing all includable snippets and tools
- helper-files  
  containing files that are needed by the library but shouldn't be exposed to end-users
- templates
  containing files that are not intended to be included but to be copied in
- meta

`library` will be the path that should be included in LilyPond's search path and serve as the root for relative `\include` links.  
`helper-files` can contain library files that are needed by snippets but shouldn't be exposed to end-users. I'm not sure but I think the `scheme-lib` could go there.

We should more strictly adhere to naming conventions. In particular I see some camelCase directories which should be renamed to dashed names. And we should reconsider the `definitions.ily` / `definition.ily` issue. Maybe it would be better to have speaking filenames altogether so end-user files won't end up including numerous `definitions.ily` files (although they are recognizable through the path). What about moving the definitions files one level up and have something like:

- editorial-tools
    - git-commands
        - example.ly
        - README.md (optional)
    - git-commands.ily

? This would make the include statement shorter and nicer:  
`\include "editorial-tools/git-commands.ily"`

Regarding the overall current directory structure I think that the intent of the different folders is quite obscure. What *is* "editorial" versus "general" versus "notation"???  
My first suggestion for a reconsideration is to start the tree with categories pointing to the "output category", e.g.

- (page) layout
- tweaks (fine-tuning output)
- text/markup
- lyrics
- specific instruments/repertoire
- notation (add functions or features)
- etc. (this hasn't been thought through enough so far)

The stylesheets section will have to be created from scratch (and will be quite powerful if we manage to provide some actual content). The idea (mainly developed by Kieren MacMillan) is to provide a hierarchical directory structure with categories like style ("fancy", concrete-publisher, etc.) paper format, instrumentation with one `.ily` file at each leaf, so one can e.g. `\include "stylesheets/henle/concert/piano.ily`. The stylesheet will then include the appropriate partial style sheets and possibly add custom configurations to it. But for the end-user this would be transparent.

---

So this is the stub for a new directory structure:

- helper-files
- library
    - instruments
    - layout
    - lyrics
    - markup
    - meta (naming?)
        - git-commands
        - lilypond-version-predicates
    - notation
    - period
    - stylesheets
    - tweaks
- meta
- templates

