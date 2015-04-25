# Recent ideas on the list

Starting from [this mail](http://www.mail-archive.com/lilypond-user@gnu.org/msg100682.html) a long discussion followed in several threads (more [arguments here](http://www.mail-archive.com/lilypond-user@gnu.org/msg101062.html)).
Original summary:
- most people in the business have moved away from taken the status quo with Finale and Sibelius for granted.
- they know that they *have* to find new answers.
- many (except a few die-hard reactionists) see that LilyPond and friends *can* offer answers to their questions
- but they also see that these are maybe not the only possible answers and
- that we (currently) can't guarantee straightforward migration paths.

The discussion was mainly about:

1. How (and if) to get publishing houses to use LilyPond?
2. Where are deficits of LilyPond?
3. How to improve the current experience and how to help the users?

**All these things need manpower to be changed!**
Here is a rough summary of the mails rather linking to them than repeating the discussion:

## Documentation and help
- improvents to existing docs (in general: is helpful and well structured but extremely extensive for new users -> clear direction to LM) 
  - [syntax highlighting](http://www.mail-archive.com/lilypond-user@gnu.org/msg100967.html)
    [#2578](https://code.google.com/p/lilypond/issues/detail?id=2578)
    [#1005](https://code.google.com/p/lilypond/issues/detail?id=1005)
  - improve searching/search options
  - [tags](http://www.mail-archive.com/lilypond-user@gnu.org/msg101096.html) for documentation sections
  - [links](http://www.mail-archive.com/lilypond-user@gnu.org/msg101103.html) from [glossary](http://lilypond.org/doc/v2.18/Documentation/music-glossary/) to [NR](http://lilypond.org/doc/v2.18/Documentation/notation/index.html)
  - [screen casts](http://benlemon.me/blog/music/lilypond/operation-lilypond)
  - interactive guide like [this](https://code.google.com/p/lilypond/issues/detail?id=4200)
    - [combined](http://www.mail-archive.com/lilypond-user@gnu.org/msg100968.html) with [lilybin](http://lilybin.com/) ?

   - Creating LilyPond Object Models (explanation of contexts – Voice etc.) (Calixte)
   - explain spacing in a simple way (making use of .-syntax and simple examples) (Joram?)
- [tutorials](http://www.mail-archive.com/lilypond-user@gnu.org/msg100979.html) (templates with comments) (partially: Joram)  
  - [Gap](http://www.mail-archive.com/lilypond-user@gnu.org/msg100969.html) between Learning Manual and Notation reference,
  Questions:
    - [where](http://www.mail-archive.com/lilypond-user@gnu.org/msg100979.html) to put them (existing places: *Scores of Beauty*, [openlilylib/tutorials](http://lilypondblog.org/category/using-lilypond/tutorials/))
    - maybe keep the idea of a "book" in mind, also: presentation (seminar), html (web)
  - [how to?](http://www.mail-archive.com/lilypond-user@gnu.org/msg100978.html)
    - How to add slur, another voice, articulation, instrument, tuplet, closing barline?
    - How to change input language, tempo, staff size, angle of beam?
    - How to adjust page margins, group instruments, import MusicXML,... ?
    - Very many such questions [possible](http://www.mail-archive.com/lilypond-user@gnu.org/msg101002.html)

- coding [style](http://www.mail-archive.com/lilypond-user@gnu.org/msg100983.html), project structure guidelines, [best practice](http://www.mail-archive.com/lilypond-user@gnu.org/msg100973.html) 
  ([Kieren](http://www.mail-archive.com/lilypond-user@gnu.org/msg101010.html)
  [...](http://www.mail-archive.com/lilypond-user@gnu.org/msg101089.html)?)
  - in documentation: [Usage Chapter 5](http://www.lilypond.org/doc/v2.18/Documentation/usage/suggestions-for-writing-files)
  - [standard ly file layout](http://www.mail-archive.com/lilypond-user@gnu.org/msg101015.html) would help possible gui frontends; standard debated
  - Balance between [flexibility and standards](http://www.mail-archive.com/lilypond-user@gnu.org/msg101026.html)
  - opinions and experience wrt. \relative
- examples (make own work public for others to get ideas about how to structure files and do tweaks etc.)
- [overview](http://www.mail-archive.com/lilypond-user@gnu.org/msg101135.html)
  [images](http://joramberger.de/files/lilypond_visualindex.pdf)
 
## Mutopia improvements
  - [shortcomings](http://www.mail-archive.com/lilypond-user@gnu.org/msg100856.html)
    - coding style/structure (see above, reusability debated)
    - up-to-date versions ([milestones](https://github.com/MutopiaProject/MutopiaProject/milestones))
    - quality of output: Basic means for improvements:
      - increase paper margins [#141](https://github.com/MutopiaProject/MutopiaProject/issues/141)
      - use another text font
      - manually improve page and line breaking (difficulty: A4 and letter requirement)
  - there is [work ongoing](http://lilypondblog.org/2014/12/catching-up-with-the-mutopia-project/)
  - increase visibility of good scores [#355](https://github.com/MutopiaProject/MutopiaProject/issues/355)
  - [comparison](http://www.mail-archive.com/lilypond-user@gnu.org/msg100860.html) IMSLP <-> Mutopia 
    - merge has been [abandoned](http://imslp.org/wiki/IMSLP:Community_Projects/Mutopia_score_archive)
      ([talk](http://imslp.org/wiki/IMSLP_talk:Community_Projects/Mutopia_score_archive))
    - different goals, complementing (310k vs. 1900, scans vs. editable, usable vs. open source, ...)
    - link source from IMSLP to mutopia to provide sources and increase visibility
  - followed by a [debate](http://www.mail-archive.com/lilypond-user@gnu.org/msg101175.html) on hand engraved vs. computer-assisted scores (["Limits of algorithmic typesetting"](http://www.mail-archive.com/lilypond-user@gnu.org/msg101189.html))
 
## import/export:
[Important](http://www.mail-archive.com/lilypond-user@gnu.org/msg100685.html) for converting workflows from existing programs
- formats:
  - MEI support
  - musicXML support
- proof of concept: XYZ score -> MEI/MusicXML -> Lilypond (+stylesheet) -> beautiful pdf (with low amount of manual work)

## Score creation cases
[Scenarios](http://www.mail-archive.com/lilypond-user@gnu.org/msg100795.html)
- producing scores "for the day" - editions without specialized demands and not necessarily intended for extra-long maintainment. 
- producing scores on short notice
- process existing material (either from the archives or from heterogenous contributors' systems)
- scholarly editions and edition series with a long-term horizon.

## why should a user choose LilyPond
- [make a blog](http://www.mail-archive.com/lilypond-user@gnu.org/msg100832.html)
- [real-life](http://www.mail-archive.com/lilypond-user@gnu.org/msg100832.html) example for quick score creation (using lilybin)
- open-source, no [vendor lock-in](http://www.mail-archive.com/lilypond-user@gnu.org/msg100690.html) (but: can we guarantee the future?)
- ["following the best traditions of classical music engraving."](http://www.lilypond.org/introduction.html)
- Not the best tool for [composing](http://www.mail-archive.com/lilypond-user@gnu.org/msg100925.html)
  - discussing real-world [examples](http://www.mail-archive.com/lilypond-user@gnu.org/msg100952.html)

### Additional pros and cons for publishing houses
Coming with the [question](http://www.mail-archive.com/lilypond-user@gnu.org/msg100690.html) whether it is a goal to [support](http://www.mail-archive.com/lilypond-user@gnu.org/msg100798.html) them and how LilyPond could profit.

Pros:
- version control, collaborative workflows

Cons:
- Limited support ressources (could be changed with engagement of publishers)

## Visibility
- free scores: Mutopia (see above)
- [Music schools](http://www.mail-archive.com/lilypond-user@gnu.org/msg100811.html)
  (but: considered not a "professional tool" = learning for which future?, learning curve of text input)
- acceptance by music schools and therefore by publishers [needed](http://www.mail-archive.com/lilypond-user@gnu.org/msg100813.html)

## General issues:
- how to [delete a measure from all staves](http://www.mail-archive.com/lilypond-user@gnu.org/msg100923.html) 
  - (perhaps %n ... | )
  - possible in [Denemo's](http://www.mail-archive.com/lilypond-user@gnu.org/msg100927.html) layout
  - now an Issue for Frescobaldi [#678](https://github.com/wbsoft/frescobaldi/issues/678)
- separation of content and layout
  - discuss after OLL stylesheets, [gridly](https://github.com/openlilylib/openlilylib/tree/master/ly/gridly) and edition engraver progress
- default margins (see "Mutopia" above)
- contributors [needed](http://www.mail-archive.com/lilypond-user@gnu.org/msg101143.html)


- Frontend
  - Frescobaldi: simplified rendering -> towards gui

---
Please *do* add keywords of important points that are missing and link to the mail where this is discussed. Please *do not* write long arguments directly in this wiki.