### How to split a single file into separate tracks

Make sure you have the following ready before starting:
* A lossless image file (FLAC, Wave, APE, WavePack, etc…)
* The corresponding .cue file

Run the Flacon and then customize it to your preferences:
1. Set the **Directory** where the output files will be saved. In this directory, subdirectories will be created according to the **Pattern**, see the next item.
2. Set the **Pattern** for album directories and track file names.  
I recommend `%a/{%y - }%A/%n - %t`, and the tracks will be laid into the following structure:

    * The Beatles
        * 1965 - Help
            * 01 - Help.flac
            * 02 - The Night Before.flac
            * ...

3. Set the preferred **Format** for the output files.
![Customize the Flacon](https://user-images.githubusercontent.com/854935/128082253-bbb70be7-43e4-4e7c-8996-e1823fe3f7ea.png)


Now click the **Add disc** button and select your cue or audio file in the dialog. 
Below shows the program ready to convert. If the **Convert** button is inactive, see the following question in this FAQ.
![Ready to convert](https://user-images.githubusercontent.com/854935/128085719-4bebafb1-38f3-4563-8f3a-cc305b3a49ea.png)
By clicking on the cover image, you can choose another cover.

It remains only to click the **Convert** button. Please sit back and relax while Flacon converts your audio.

---

### I add the file but **Convert** button is not active
The most common reason is that the program could not automatically select audio file for CUE and vice versa. To convert, you need 2 input files, an audio file containing an album and a CUE containing meta information (the mandatory is the length of the tracks). Most often, these files have similar names, and the program successfully selects a pair. But sometimes it's not.

Below shows the program when one of the files is not found. Note the red icon and the empty line in the Audio or Tracks field.

If you selected CUE, and the program did not find the audio file, then the window looks like this. 
![No CUE](https://user-images.githubusercontent.com/854935/128090684-3ceef779-ad25-4faa-99fb-dc2a91e8d190.png)

Pay attention the empty Audio line and question marks in the length of the last track. You will have to help the program by specifying the correct audio file by clicking on the button with a colon.

If you selected Audio, and the program did not find the CUE, then the window looks like this. 

![No Audio](https://user-images.githubusercontent.com/854935/128090108-557209e4-079a-427d-b3c6-ff9b751a042e.png)

Pay attention to the the empty Tracks line. Just click on the triangle and select " Select another CUE file..."
![No Audio fix](https://user-images.githubusercontent.com/854935/128090118-f5a3a24f-a43e-41a0-bdc8-e8f73610b71b.png)

Also pay attention to the red error icon. If you hover the mouse over it, you will see a list of errors why the program cannot convert the file, something like.

![Error message](https://user-images.githubusercontent.com/854935/128418122-5ed1a1ce-92ff-4191-8f34-9bea9dfef423.png)  
  

If nothing helps, run the program from the console in debug mode.

**Linux users** Open the terminal program (konsole, GNOME Terminal, etc) and type:
```
flacon --debug
```

**MacOS users** Run the Terminal application and type:
```
/Applications/Flacon.app/Contents/MacOS/Flacon --debug
```


Linux users should make sure that all the necessary codecs are installed. You can see the list of programs in the preferences dialog (main menu > Preferences > Programs).

---

### When I add a CUE file, the program does not find the audio file, although it is present. And vice versa CUE is not found when selecting an audio file.

It looks like you are using **Flatpak** version of the program and the files are located outside your home directory. The reasons for this are described below.
 
Right now you can do the following:
* Use the [AppImage](https://github.com/flacon/flacon/releases/latest/) version of the program.
* Manually select both CUE and audio files for the album in the program.
* Give the program access to all files. 
   * In the console, run the command `flatpak override --user --filesystem=/path/to/mountpoint com.github.Flacon`.
   * You might also find [flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal), a GUI application for managing flatpak permissions useful.

Flatpack uses so-called [Portals](https://docs.flatpak.org/en/latest/sandbox-permissions.html). When you select a file in the file opening dialog, the program gets access to this file, because the user explicitly specified it. This approach works for programs such as a text editor, but not for Flacon. When you chose CUE, my program searches for audio files in the same directory. Additionally, it scans the directory and subdirectories for cover images. By default, Flatpack blocks such a search, i.e. you explicitly requested a CUE file, and the program has access to it, but does not have access to other files in this directory. To mitigate this, we requested the rights to the entire home directory.

---

### The Flacon splits one big audio file into tracks, why not add a function for converting already split albums?

This functionality was added in version 7.0.0. So now you can work with already split albums. At the same time, Flacon is not just an audio converter, but a splitter, and you still need a CUE file. But if you used the "Create per track CUE sheet" option, then working with a splitted album is no different from the first one.

---

### I don't need to split the audio, I just want to change the audio format and tags in the existing audio file.
Flacon is not just an audio converter, but a splitter, and you need a CUE file. If you need to change the audio format or meta-information of an individual audio file and you do not have a CUE-file, then you should use another audio converter program.

I am sometimes asked to add audio converter functionality to the program. I don't like the idea of universal programs. Universal programs make all their functions less convenient than specialized programs. But I am ready to think about creating a separate program for it. 

But I don't want to write _yet another converter_, the new program must have a _killer feature_. Tell me what you are not satisfied with the existing converters, what features you lack, and this may will be the reason for writing a new program.

---

### I have FLAC, WavPack and APE files, after the "split" of a given track from the big file there is another process of "encoding" which I fear re-encodes the audio file. I'm afraid re-encoding lowers the quality.

This is not a problem, since FLAC, WavPack, and AAC are [lossless  formats](https://en.wikipedia.org/wiki/Lossless_compression#Audio). Therefore, re-encoding preserves bit-to-bit quality. It's like using zip+unzip + zip+unzip, on output you get a absolutely same file as input.

Logic of the program so:
1. The Flacon start decode the big audio file to WAV.
2. Knowing the bitrate and sample rate of the original audio, the program knows how many bytes belongs to each track.  
3. The program reads this number of bytes of the track. If transcoding option is enabled, then the program change the bitrate and/or sample rate of WAV data.
4. This data is saved to the per-track WAV files.
5. The program encode per-track WAVs to the requested output format.

*You can read more information in [this discussion](https://github.com/flacon/flacon/issues/103).*

---
### In some cases users have multiple targets, for example, laptop, phone, and so on, and need to use different options for each case, especially with respect to encoding type and rate.

1. Open the settings dialog from the main menu, and create a new profile by clicking the "+" button.  
![New profile button](https://user-images.githubusercontent.com/854935/121775935-0043b380-cb93-11eb-9c74-3586ffa24eb8.png)

2. Specify the profile name and the format for the output audio files.  
![New profile dialog](https://user-images.githubusercontent.com/854935/121776255-83b1d480-cb94-11eb-8f2e-e452cd2f3214.png)

3. Set a separate directory for the output files.  
![Снимок экрана 2021-06-12 в 15 42 06](https://user-images.githubusercontent.com/854935/121776371-1fdbdb80-cb95-11eb-8dd5-b1f364c3ed42.png)

4. When you want to encode audio for this device, just select a new profile and the files will be saved in a separate directory.  
![Снимок экрана 2021-06-12 в 15 48 58](https://user-images.githubusercontent.com/854935/121776487-d213a300-cb95-11eb-93fe-2c875d252f64.png)


---

### Do you have plans to release a Windows version?

I don't use Windows in my life. So I have no plans to release the program for Windows. 

The Flacon was ported to Haiku and OS/2 without any problems. Therefore, I think the program may be successfully built and run under Windows. If you are ready to build and maintain a port for Windows, contact me by [email](sokoloff.a@gmail.com) or create an [issue](https://github.com/flacon/flacon/issues).

