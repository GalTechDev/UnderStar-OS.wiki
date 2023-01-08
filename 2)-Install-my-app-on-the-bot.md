They have 2 way to set up your app on your bot.
## Way 1 : Download from web

This is the best way for the GitHub user with a public repository or direct access to a .zip file containing your project.
>1. Run `/config` command, go to `application`, click `add link` button, set the name and the link.

>1. ~~Start the bot and run the command `/apt-add_product` with the name of the application and the link to download.~~

>2. Run `/config` command, go to `application`, choose your app, click `download` and `install`

>2. ~~Now run the command `/apt-download` with the application name.~~

>3. ~~After the bot restarts, run the command `/apt-install` with the app name.~~

>4. After the bot restarts, you should have access to your application.

## Way 2 : Manual install

Actually, there is no easy way to do this, but that's all the manipulation you need to do.

### Add the app in `app` folder
![image](https://user-images.githubusercontent.com/81401725/206838823-7173f8f2-5a5a-4983-8651-d76541cb4d2d.png)

### Create a new folder in `save/app` folder with the same name of your app folder.

If you have additionnal file you can add them in the folder.

### Edit `installed_app.py` file in `save/system` folder.
Add an import line like : `import app.my_app as my_app`
Add an item in all_app dict like : `"my_app":my_app`

You should have something like this : 

![image](https://user-images.githubusercontent.com/81401725/206839319-ed4132ab-7ef1-4d51-9b48-ac3ae87d03e9.png)

Then :

>1. Run `/config` command, go to `application`, choose your app, click `install`

>1. ~~Start the bot and run /apt-install command with the name of the app.~~

>2. After the bot restart run you should have acces to your app.







