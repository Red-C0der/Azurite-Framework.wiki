# Creating a hook

1. Decide what identifier you want to use. Usually you use something like 'com.myname.shortname' where com.myname can be your domain if you have one, or myname can be a nickname. Finally shortname should be a short but descriptive name of your hook / module or what else.
2. Create an empty directory inside the 'hooks' directory of azurite and use your identifier as the name.
3. Create a 'hook.py' file inside the new directory. Note that hook.py MUST be lowercase!

Your directory structure should look something like this now:

```
Azurite/
    hooks/
        com.myname.shortname/
            hook.py
    modules/
    main.py
    ...
```