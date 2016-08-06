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

So, you're still reading? Then let's start writing a hook. (I guess that at this point you already know what functionality / enhancements your hook will do).


## Writing the hook

After you have opened the `hooks.py` file (not the template) insert this block of code at the top:

```
# coding: utf-8
import os,sys,inspect
sys.path.insert(0,os.path.dirname(os.path.dirname(os.path.abspath(inspect.getfile(inspect.currentframe()))))) 
from Hook import Hook
```

This will allow you to use special characters, let you import the `Hook.py` template and the import that.

Next up you should insert this block:

```
class CustomHook(Hook):
    def __post_init__(self):
        self.name = 'Hello World Hook'
        self.identifier = 'tk.red_c0der.helloworld'
        self.description = 'My awesome hook!'
        self.version = '1.0.0'
        self.target_version = '1.0.0'
        self.target_os = ['osx', 'linux', 'windows', 'ios', 'android']
        self.dependencies = {
            'hooks': [],
            'modules': [],
            'python_modules': []
            }
```







