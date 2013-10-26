I ported the application to C++. I renamed the translation files for the previous version. Now the "About_Translators", "flacon", and "flacon_desktop" resources are for the new version, resources for the old version have a "python" prefix.

Mainly, the strings are unchanged, but the structure of the files has changed, so new translations are half-empty. Below are the simple instructions to transfer the lines from the old file to the new one.

1 Download the "Phrase book" for your language from [this page](http://razor-qt.org/tmp/flacon/).

2 Download the new translation file from transifex.com.
![Download TS file](http://i.imgur.com/U6ij8er.png)

3 Open the .ts file in QT Linguist and add the downloaded "Phrase book" (.qph file) to the program.
![Add Phrase book](http://i.imgur.com/v9wk0YH.png) 

"Now, in "Phrases and guesses" will be proposed translations from the old file. All you need is to select the appropriate string (correct if needed).
![Phrases book](http://i.imgur.com/upTdLiC.png) 

 4 Finally upload the translated .ts file to transifex.com
![Uploading](http://i.imgur.com/EZxCpoq.png)

_Thank you very much for your translation effort._