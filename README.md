# What is this?

It is a less lengthy (in duration) commitment lock than [curbox](https://curbox.app/docs/reducers/commitment-lock/)'s. It can stop you from bypassing self-control measures from other apps by disabling accessibility; Pair it with other apps for stronger control.

It uses shizuku (once) to grant the write secure settings permission, without root.

What can it do
- A delay, forces you to wait some (variable) seconds inside the app to disable or modify the settings to be weaker.
    - Hold finger on screen option 💔, and you can make it move about to annoy you
    - Different delays for different apps
- Typing challenge (custom text/random text)
- Delay entry to other apps
- Protect the apps for your self-control such as accessibility/draw over other apps/usage permission
    - Can use the OwnDroid API to:
        - Stop clearing of data/uninstalling protected apps
        - Stop changing date/time settings
        - Stop changing the DNS
        - Safe mode
    - Shizuku to keep on the appear on top and usage data permissions for an app. With the [thedjchi's shizuku fork](https://github.com/thedjchi/Shizuku) can use the API to restart after it gets stopped
- Bedtime - no changing settings then

**NOTES**: 
- OwnDroid can potentially be activated by Dhizuku without a factory reset
- You can still use ADB to shut it off (unless you disable it, that's an option in OwnDroid anyway)
- You could switch users (again, that's an option in owndroid)
- Was vibecoded with claude.
