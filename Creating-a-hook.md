# Creating a hook

### File structure

1. Decide what identifier you want to use. Usually you use something like `com.myname.shortname` where `com.myname` can be your domain if you have one, or myname can be a nickname. Finally `shortname` should be a short but descriptive name of your hook / module or what else.
2. Create an empty directory inside the `hooks` directory of azurite and use your identifier as the name.
3. Create a `hook.py` file inside the new directory. Note that `hook.py` MUST be lowercase!

Your directory structure should look something like this now:

```
Azurite/   # Top level directory
    hooks/   # Holds all hooks and the Hook template class
        com.myname.shortname/   # Your hook
            hook.py   # The code of your hook
        Hook.py   # Hook template
        ...
    modules/
        ...
    main.py
    ...
```

### Before you start coding

Before you begin to code your awesome hook, you should pay attention to this:

* Hooks can only hook into already existing methods (either from azurite or some modules)! So if you want to make bigger projects or use the built in shell you should write a module.
* You might not be able to hook into all methods from other people's modules, but for the most part it should work fine.
* Before continuing check if your identifier or hook name (define later) is not used by any other hook or module. (This tool might help you: Not available yet :( ).
