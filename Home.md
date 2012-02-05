# FAQ

## Why doesn't KeyFinder write to my files during analysis?
If you want this automatic behaviour, go to Preferences (or Preferences > Tags , prior to v1.1.9) and check the relevant box.
Alternatively, once you've run a batch job, select all the files you want to write to and then right-click > Write key to tags.

## Why doesn't KeyFinder use the [Camelot codes](http://www.harmonic-mixing.com/Images/camelotHarmonicMixing.jpg)?
Because they're the intellectual property of Mixed In Key. KeyFinder allows you to specify custom codes in the Preferences pane.

## Why won't KeyFinder write to the Key tag in my MP4 files?
Because your mp4 files don't have a Key tag; iTunes metadata objects don't support it. The Key tag is quite limited anyway, as it only has space for three characters. I recommend using Grouping (if you're a Serato user) or Comment (if you're a Traktor user). They are supported by more formats and are visible in iTunes.

## Why does the Windows version crash on opening?
Because it's brand new and ibsh isn't sure what he's doing yet. It will get better, especially if you help out! You may be missing some of these libraries:

* **Missing MSVCR100.dll**: It may just be the one file missing, so try downloading the zip file from [here](http://www.dll-files.com/dllindex/dll-files.shtml?msvcr100) and extracting into the KeyFinder folder (credit to [Djstylez23](http://serato.com/forum/discussion/526065#5896117)). Alternatively, you're missing run-times for Microsoft Visual C++ 2010, which you should be able to download from [Microsoft](http://www.microsoft.com/download/en/details.aspx?id=5555) (Credit to [Papa Midnight](http://serato.com/forum/discussion/526065#5801725)).

## Can I use KeyFinder on the command line?
Sort of. Call the executable with the command line arguments **-f filepath** to have the key estimate printed to stdout (and/or any errors to stderr). If you also use the switch **-w** it will try and write to tags. Preferences from the GUI are used to determine the exact operation of the CLI.
Don't forget that the Mac binary is buried in the .app bundle, so your command line will look something like:
./KeyFinder.app/Contents/MacOS/KeyFinder -f ~/Music/my_track.mp3 [-w]