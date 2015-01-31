Activating `openLilyLib` automatically loads some common functionality so you can expect some syntax extensions right away. This is true for end users (i.e. document editors) as well as for library authors that have access to that functionality without further tasks.

##### LilyPond version predicates

Version predicates are ways to create switches to conditionally execute code based on the LilyPond version that is currently running. This makes it possible to support changing syntax in library functions. The available predicates are `lilypond-greater-than?`, `lilypond-greater-than-or-equal?`, `lilypond-less-than?`, `lilypond-less-than-or-equal?` and `lilypond-equals?`. They can be passed either a version string or a list of three numbers, like 

```lilypond
#(if (lilypond-greater-than? "2.19.7") #t #f)
#(if (lilypond-less-than? '(2 19 6) #t #f)
```