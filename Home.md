# FAQ

## KeyFinder crashed! What do I do?
You know when you're DJing, and the dancefloor's packed and good times are all about, and that one guy comes up and asks, with a totally straight face, "won't you play something good"?

Receiving this question can feel a little like that. Of course you want everyone to have a great night, and of course I want to find bugs in KeyFinder and fix them, but the way in which the question is asked often provokes one reaction above all others. It is commonly abbreviated WTF.

So, if you're having trouble with KeyFinder, either raise an issue here on github, or send me an email, but make sure it's detailed. If I can't understand your message, and can't **recreate your problem**, I usually can't fix it. So the best thing is to recreate it for yourself, and describe exactly what you did, unambiguously, step-by-step.

* Tell me the KeyFinder version number. You can get it from the About screen.
* Tell me which OS and version you're using.
* Are there any error messages? Does the application close down? Does the OS show any messages? If you can't describe something, how about a couple of screen shots?
* If you do the same operation multiple times, does it always fail in the same way, or on the same file?
* And finally a quote, from [a very good article on this subject](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html): _Above all, be precise. Programmers like precision_.

## Why doesn't KeyFinder write to my files during analysis?
If you want this automatic behaviour, go to Preferences (or Preferences > Tags , prior to v1.9) and check the relevant box.
Alternatively, once you've run a batch job, select all the files you want to write to and then right-click > Write key to tags.

## Why doesn't KeyFinder use the [Camelot codes](http://www.harmonic-mixing.com/Images/camelotHarmonicMixing.jpg)?
Because they're the intellectual property of Mixed In Key. KeyFinder allows you to specify custom codes in the Preferences pane.

## Why won't KeyFinder write to the Key tag in my MP4 files (or "why does the Key Tag column say N/A")?
Because your mp4 files don't have a Key tag; iTunes metadata objects don't support it. The Key tag is quite limited anyway, as it only has space for three characters. I recommend using Grouping (if you're a Serato user) or Comment (if you're a Traktor user). They are supported by more formats and are visible in iTunes.

## The Windows versions says it's missing MSVCR100.dll. What do I do?
You're missing run-times for Microsoft Visual C++ 2010. Try running the redist.exe from the KeyFinder zip file, or you can download from [Microsoft](http://www.microsoft.com/download/en/details.aspx?id=5555) (Credit to [Papa Midnight](http://serato.com/forum/discussion/526065#5801725)).

## Can I use KeyFinder on the command line?
Sort of. Call the executable with the command line arguments **-f filepath** to have the key estimate printed to stdout (and/or any errors to stderr). If you also use the switch **-w** it will try and write to tags. Preferences from the GUI are used to determine the exact operation of the CLI.

Don't forget that the Mac binary is buried in the .app bundle, so your command line will look something like:

./KeyFinder.app/Contents/MacOS/KeyFinder -f ~/Music/my_track.mp3 [-w]