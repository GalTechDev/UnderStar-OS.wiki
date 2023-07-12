## 1) Make your project folder.

![image](https://user-images.githubusercontent.com/81401725/206836202-d21ed807-57b9-47ea-8156-9e10fbdf8548.png)
> **Warning** ! Unlike this example, the name of your folder is important and must not contain: spaces or special characters
## 2) Create a `__init__.py` file.
![image](https://user-images.githubusercontent.com/81401725/206836307-db6ebfee-52e6-4c1d-9536-40130961b7ee.png)

> Note : Im using VS Code

## 3) import and setup.

Write in your new file this code:

    from understar import lib

    Lib = lib.App()

![image](https://user-images.githubusercontent.com/81401725/206837562-0f3c30bc-8333-49f5-80e0-9f900a47d3c4.png)


> Note : you must use this variable name, for better development condition you can copy the lib file in your project and import it instead of `system.Lib` which is the Lib file of the bot (only during development).
