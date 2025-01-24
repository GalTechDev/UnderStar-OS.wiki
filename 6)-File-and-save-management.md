Let’s talke about save.

You can save file on the bot that will not be delete if you want to remove or update the app from the bot.
Your file is save in a directory specific to your app, you dont have to worry about compatibility with the other apps files.

# File
### Add a new file
```py
    def save_file():
        Lib.save.add_file(name="filename.txt", save_path="subfoldername", over_write=False)

```

`save_path` if optional, if file existe and `over_write` set to false, a `FileExistsError` Exception will be raise


### Remove a file
```py
    def save_file():
        Lib.save.remove_file(name="filename.txt", save_path="subfoldername")

```


### Write in a file
```py
    def write_file(msg):
        Lib.save.write(name="filename.txt", save_path="subfoldername", data=msg, binary_mode=False)

```

### Read a file
```py
    def read_file():
        msg = Lib.save.read(name="filename.txt", save_path="subfoldername", binary_mode=False)
        return msg

```

### Read a json file
```py
    def json_read():
        data = Lib.save.json_read(name="filename.txt", save_path="subfoldername")
        return data

```

### Open a file
```py
    def open_file():
        file = Lib.save.open(name="filename.txt", save_path="subfoldername", mode="r")
        msg = file.read()
        file.close()
        return msg

```

### Check if file in folder
```py
    def existe():
        do_existe = Lib.save. existe(name="filename.txt", save_path="subfoldername")
        return do_existe

```

# Folder

### Add a new folder
```py
    def add_folder():
        Lib.save.add_folder(save_path="subfoldername", ignore_exception=False)

```

### Remove a folder
```py
    def remove_folder():
        Lib.save.remove_folder(save_path="subfoldername")

```

### Get a folder content
```py
    def get_files():
        Lib.save.get_files(save_path="subfoldername")

```

### Get a folder tree
```py
    def get_tree():
        Lib.save.get_tree(save_path="subfoldername")

```

### Get a complet path to file/folder
```py
    def get_full_path():
        Lib.save.get_full_path(name="filename.txt", save_path="subfoldername")

```

# Context of use

The file manager will only work after the on_ready event.

This mean that you can’t use a Lib.save methode directly in the main of your app, instead use the `on_ready` event :

```py
   @Lib.event.event()
   async def on_ready():
       print(Lib.save.get_tree())

```


