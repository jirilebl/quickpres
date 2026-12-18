# quickpres

HTML scrolling presentation for math classes with LaTeX syntax for math (using
MathJax).  The advantage of a scrolling presentation over slides is that you
unhide stuff slowly and it more mimics a board.  You can "zoom out" to see more
of the "board" or scroll back so that past things don't just disappear into
oblivioun.  No more "this definition at the end of the slide just disappeared"
when the new slide gets shown.

Simple syntax converted into HTML that is displayed with a web browser.  The
syntax is explained in the sample presentation pres.prs.  You should run
`./quickpres.pl` in this directory to generate pres.html, which you then view
in a browser.  To see the syntax, just view the
[pres.prs](https://github.com/jirilebl/quickpres/blob/master/pres.prs)
file in a text editor.
Internet access is required to run the presentation due to MathJax
and JQuery, you could try editing the file to use a local installation,
but that seems quite difficult.

For a demo output see the
[pres.html](https://jirilebl.github.io/quickpres/pres.html) file.

## Some more hacky scripts

The `runinfirefox.sh` is a very simple script that when passed the name without
extension say `./runinfirefox.sh pres` will start a python http server and runs
firefox on pres.html.  This will work only if you have Linux.

The `buildprswatch.sh` is an even more Linux/GNOME specific script for writing
presentations.  You need zsh, epiphany (gnome web), and gvim.  You start it as
`./buildprswatch.sh pres` and it starts an editor (gvim, if you want another
editor, you have to edit the script) on pres.prs, starts epiphany
on pres.html.  Whenever you save, the script will rerun quickpres (with -A),
and epihpany automatically reloads.  You might need to edit this script to suit.
