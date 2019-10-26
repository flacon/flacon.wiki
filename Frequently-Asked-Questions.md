## Q. The Flacon splits one big audio file into tracks, why not add a function for converting already split albums?

I don't like the idea of universal programs. Universal programs make all their functions less convenient than specialized programs. But I am ready to think about creating a separate program for it. 

But I don't want to write _yet another converter_, the new program must have a _killer feature_. Tell me what you are not satisfied with the existing converters, what features you lack, and this may will be the reason for writing a new program.

---
## In some cases users have multiple targets, for example, laptop, phone, and so on, and need to use different options for each case, especially with respect to encoding type and rate.

Now the program does not support profiles. If you need it, vote for this in the [issue](https://github.com/flacon/flacon/issues/105).

But the program can use different configuration files (defined by the command line option). So if you use Linux, you can get it right now using a few shortcuts. In this example we create a profile for the **phone**. 

1. Create _~/.local/share/applications/_ directory, if it does not exists. 
   ```mkdir ~/.local/share/applications/```

2. Copy the Flacon .desktop file to the new directory. 
   ```cp /usr/share/applications/flacon.desktop ~/.local/share/applications/flacon-phone.desktop```

3. Edit the new .desktop file. Change the following fields:
    * **Exec**, add --config parameter, so the line should look like (replace the /home/sokoloff/ with your home directory):
     ```Exec=flacon --config /home/sokoloff/.config/flacon/phone.conf %U```
    * **Name**, add profile name as suffix. ```Name=Flacon (phone)```
    * If you wish, add suffix to the **GenericName**. ```GenericName=Audio File Encoder (phone)```
    * If you wish, change **localized Name** and **localized GenericName**.  ```Name[ru]=Flacon (phone)``` ```GenericName[ru]=Конвертер аудио файлов (phone)```

Now you will have 2 shortcut sin the application menu. 

[[images/faq_app_menu.png]]

The program launched through the second shortcut will use your own settings file ```~/.config/phone.conf```.