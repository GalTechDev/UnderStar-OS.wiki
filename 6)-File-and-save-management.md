Let’s talke about save.

You can save file on the bot that will not be delete if you want to remove or update the app from the bot.
Your file is save in a directory specific to your app, you dont have to worry about compatibility with the other apps files.

# File
## Add a new file
```py
    def save_file():
        Lib.save.add_file(name="filename.txt", save_path="subfoldername", over_write=False)

```

`save_path` if optional, if file existe and `over_write` set to false, a `FileExistsError` Exception will be raise


## Remove a file
```py
    def save_file():
        Lib.save.remove_file(name="filename.txt", save_path="subfoldername")

```


## Write in a file
```py
    def write_file(msg):
        Lib.save.write(name="filename.txt", save_path="subfoldername", data=msg, binary_mode=False)

```

## Read in a file
```py
    def read_file():
        msg = Lib.save.read(name="filename.txt", save_path="subfoldername", binary_mode=False)
        return msg

```

## Open a file
```py
    def open_file():
        file = Lib.save.open(name="filename.txt", save_path="subfoldername", mode="r")
        msg = file.read()
        file.close()
        return msg

```

# Folder

## Add a new folder
```py
    def add_folder():
        Lib.save.add_folder(save_path="subfoldername", ignore_exception=False)

```
