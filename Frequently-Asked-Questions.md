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

### Hi, do you have plans to release a Windows version?

I don't use Windows in my life. So I have no plans to release the program for Windows. 

The Flacon was ported to Haiku and OS/2 without any problems. Therefore, I think the program may be successfully built and run under Windows. If you are ready to build and maintain a port for Windows, contact me by [email](sokoloff.a@gmail.com) or create an [issue](https://github.com/flacon/flacon/issues).

