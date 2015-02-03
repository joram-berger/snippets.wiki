Activating `openLilyLib` automatically loads some common functionality so you can expect some syntax extensions right away. This is true for end users (i.e. document editors) as well as for library authors that have access to that functionality without further tasks.

##### LilyPond version predicates

Version predicates are ways to create switches to conditionally execute code based on the LilyPond version that is currently running. This makes it possible to support changing syntax in library functions. The available predicates are `lilypond-greater-than?`, `lilypond-greater-than-or-equal?`, `lilypond-less-than?`, `lilypond-less-than-or-equal?` and `lilypond-equals?`. They can be passed either a version string or a list of three numbers, like 

```lilypond
#(if (lilypond-greater-than? "2.19.7") #t #f)
#(if (lilypond-less-than? '(2 19 6) #t #f)
```

##### Logging functionality

`openLilyLib` provides a set of logging commands that are primarily intended for library authors. The commands `oll:debug`, `oll:log`, `oll:warn`, `oll:error` produce respective console messages, and can be used with a `location` argument if this is available in the actual context. The first message that is actually triggered will open a log file beside the compiled file, with the name `$BASENAME.oll.log`. This contains `openLilyLib`-related log messages.

The commands take two or three arguments, an optional `location`, a format string and a value. If a location is present a respective clickable console message is produced, otherwise it will be a plain text message. The `format` string and substitution value follows Scheme's `(format)` syntax.

```lilypond
#(oll:warn "This is not an option: ~a" opt)
```

(with `opt` being a Scheme variable defined before).

The output produced by logging commands can be limited through the configuration
interface by setting

```lilypond
\setOllOption global.loglevel [#oll-loglevel-debug |
#oll-loglevel-log | #oll-loglevel-warning | #oll-loglevel-critical |
#oll-loglevel-nolog )
```

Don't forget the hash sign before the constant's name, otherwise you'd store the *name* of the constant.

