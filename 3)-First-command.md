You now have your app ready for the first command.

But you must chose wich command you want to create : text command or slash command (app_command) ?


## Adding command
```py
    @Lib.app.command(name="command name", help_text="command help", aliases=[])
    async def my_command(ctx:discord_commands.Context):
        #your code
        pass
```

## Adding slash command
```py
    @Lib.app.slash(name="command name", description="command description")
    async def my_command(ctx:discord.Interaction):
        #your code
        pass
```