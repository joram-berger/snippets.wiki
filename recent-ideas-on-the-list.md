# recent ideas on the list

Starting from [this mail]() a long discussion followed in several threads about (mainly)
1. How (and if) to get publishing houses to use LilyPond?
2. Where are deficits of LilyPond?
3. How to improve the current experience and how to help the users?

Here is a rough summary of the mails rather linking to them than repeating the discussion:

## Documentation and help
- improvents to existing docs (in general: is helpful and well structured but extremely extensive for new users -> clear direction to LM) 
  - [syntax highlighting](http://www.mail-archive.com/lilypond-user@gnu.org/msg100967.html)
    [#2578](https://code.google.com/p/lilypond/issues/detail?id=2578)
    [#1005](https://code.google.com/p/lilypond/issues/detail?id=1005)
  - [screen casts](http://benlemon.me/blog/music/lilypond/operation-lilypond)
  - interactive guide like [this](https://code.google.com/p/lilypond/issues/detail?id=4200)
    - [combined](http://www.mail-archive.com/lilypond-user@gnu.org/msg100968.html) with [lilybin](http://lilybin.com/) ?

   - Creating LilyPond Object Models (explanation of contexts – Voice etc.) (Calixte)
- tutorials (how to ...) (partially: Joram)  
  - [Gap](http://www.mail-archive.com/lilypond-user@gnu.org/msg100969.html) between Learning Manual and Notation reference,
  Questions:
    - where to put them (existing places: *Scores of Beauty*, openlilylib/tutorials)
    - maybe keep the idea of a "book" in mind, also: presentation (seminar), html (web)

- coding [style](http://www.mail-archive.com/lilypond-user@gnu.org/msg100983.html), project structure guidelines, [best practice](http://www.mail-archive.com/lilypond-user@gnu.org/msg100973.html) 
  ([Kieren](http://www.mail-archive.com/lilypond-user@gnu.org/msg101010.html)
  [...](http://www.mail-archive.com/lilypond-user@gnu.org/msg101089.html)?)
  - in documentation: [Usage Chapter 5](http://www.lilypond.org/doc/v2.18/Documentation/usage/suggestions-for-writing-files)
  - [standard ly file layout](http://www.mail-archive.com/lilypond-user@gnu.org/msg101015.html) would help possible gui frontends; standard debated
  - Balance between [flexibility and standards](http://www.mail-archive.com/lilypond-user@gnu.org/msg101026.html)
  - opinions and experience wrt. \relative
- examples (make own work public for others to get ideas about how to structure files and do tweaks etc.)
- overview images
 
## Mutopia improvements
  - coding style/structure (see above)
  - up-to-date versions (issue X)
  - quality of output 
 
## import/export:
- MEI support
- musicXML support

## General issues:
- how to delete a measure from all staves (perhaps %n ... | )
- separation of content and layout
  - discuss after OLL stylesheets and edition engraver progress


- Frontend
  - Frescobaldi: simplified rendering -> towards gui

missing: Links to mails