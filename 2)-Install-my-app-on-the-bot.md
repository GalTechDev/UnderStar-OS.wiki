They have 2 way to set up your app on your bot.
## Way 1 : Download from web

This is the best way for github user with public repository. You must have a direct acces to a .zip file with your project inside. 

>1. Start the bot and run `/apt-add_product` command with the name of the app and the link to download.

>2. Run `/config` command, go to command, chose your app, clic `download` and `install`

>2. ~~Now run `/apt-download` command with the name of the app.~~ 

>3. ~~After the bot restart run `/apt-install` command with the name of the app.~~

>4. After the bot restart run you must have acces to your app.

## Way 2 : Manual install

Actualy they have not simple way to do it but this is all the manipulation you need to do.

### Add the app in `app` folder
![image](https://user-images.githubusercontent.com/81401725/206838823-7173f8f2-5a5a-4983-8651-d76541cb4d2d.png)

### Create a new folder in `save/app` folder with the same name of your app folder.

If you have additionnal file you can add them in the folder.

### Edit `installed_app.py` file in `save/system` folder.
Add an import line like : `import app.my_app as my_app`
Add an item in all_app dict like : `"my_app":my_app`

You must have something like this : 

![image](https://user-images.githubusercontent.com/81401725/206839319-ed4132ab-7ef1-4d51-9b48-ac3ae87d03e9.png)

Then :

>1. Start the bot and run /apt-install command with the name of the app.
>2. After the bot restart run you must have acces to your app.







