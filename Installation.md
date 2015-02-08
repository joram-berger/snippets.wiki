"Installing" `openLilyLib` consists of two steps: obtaining the code and making it known to LilyPond.

### Getting `openLilyLib`

There are two (and a half) ways to obtain `openLilyLib in the first place. The easiest way is to download the repository through direct download of the [ZIP file](https://github.com/openlilylib/openlilylib/archive/master.zip) (you can also reach it through the "Download ZIP" button on the [home page](https://github.com/openlilylib/openlilylib)). This always represents the latest state of all contained projects, but it is a one-time solution.

Clearly the best way to get hold of `openLilyLib`s code is to *clone* the repository through Git. If you're not familiar with Git (or version control in general) you should still consider going that way. a) we *strongly* recommend using version control for working with LilyPond and b) there are nice introductory materials available [here on GitHub](https://help.github.com/articles/set-up-git/) that make it pretty easy to get you going. (However, we recommend working on the command line at least until you get more familiar with what actually happens under the hood.)

If you consider contributing to `openLilyLib` you should rather *fork* the repository (the `Fork` button on the top right corner of the overview window) and clone your personal copy. After that you should add the main repository with `git remote add upstream https://github.com/openlilylib/openlilylib.git`. There are other ways to do that but this is the most straightforward approach.

Both downloading and cloning can be done wherever you like on your local disk.

### Making it Available

"Installing" `openLilyLib` actually means making it available to LilyPond. You do that by adding the `/ly` directory inside the source tree to LilyPond's Include Path. To do this you can use the `-I` command line option, which you will proably want to do inside of a wrapper script. If you use [Frescobaldi](http://frescobaldi.org) as your LilyPond editing environment you can also add that directory to the LilyPond `Preference`s. *TODO: Are there more options?*

*[NOTE: In a preliminary stage of migrating existing content to the new structure you will also have to add
`openLilyLib`'s root directory to LilyPond's include path. As soon as all existing material has been moved
this additional step can be ignored.]*

Once you have completed these steps you can use `openLilyLib` through

```lilypond
\include "openlilylib"
```

This will make the contained libraries available for loading, but it will also implicitly load some common
functionality that is immediately available to your LilyPond files. For more details please refer to 
[[Basic Library Interface]].