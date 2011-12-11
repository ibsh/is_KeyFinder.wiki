# FAQ

## Why doesn't KeyFinder write to my files during analysis?
If you want this automatic behaviour, go to Preferences > Tags and check the relevant box.
Alternatively, once you've run a batch job, select all the files you want to write to and then right-click > Write key to tags.

## Why doesn't KeyFinder use the [Camelot codes](http://www.harmonic-mixing.com/Images/camelotHarmonicMixing.jpg)?
Because they're the intellectual property of Mixed In Key. KeyFinder allows you to specify custom codes in the Preferences pane.

## Why won't KeyFinder write to the Key field in my MP4 files?
Because your mp4 files don't support the Key tag, at least according to TagLib's API. The Key tag is quite limited anyway, as it only has space for three characters. I recommend using Grouping (if you're a Serato user) or Comment (if you're a Traktor user).

## Why does the Windows version crash on opening?
Because it's brand new and ibsh isn't sure what he's doing yet. It will get better, especially if you help out! You may be missing some of these libraries:

* **Missing MSVCR100.dll**: It may just be the one file missing, so try downloading the zip file from [here](http://www.dll-files.com/dllindex/dll-files.shtml?msvcr100) and extracting into the KeyFinder folder (credit to [Djstylez23](http://serato.com/forum/discussion/526065#5896117)). Alternatively, you're missing run-times for Microsoft Visual C++ 2010, which you should be able to download from [Windows Update or Microsoft's website](http://answers.microsoft.com/en-us/windows/forum/windows_7-windows_programs/the-program-cant-start-becuase-msvcr100dll-is/5c9d301a-2191-4edb-916e-5e4958558090) (Credit to [Papa Midnight](http://serato.com/forum/discussion/526065#5801725)).

* [SHOULD BE FIXED NOW] **Missing mingw10.dll**: Extract [this archive](http://www.dll-files.com/dllindex/dll-files.shtml?mingwm10) into the KeyFinder folder (Credit to [Br4M](http://www.djtechtools.com/forum/showpost.php?p=370994&postcount=6)).

* [SHOULD BE FIXED NOW] **Missing libgcc_s_dw2-1.dll**: Put [this file](http://pt.sourceforge.jp/projects/sfnet_openmarias/downloads/libgcc_s_dw2-1.dll/) in the KeyFinder folder (Credit to [Br4M](http://www.djtechtools.com/forum/showpost.php?p=370994&postcount=6)).