# What is this?

It is a much weaker commitment lock than [curbox](https://curbox.app/docs/reducers/commitment-lock/)'s. It can stop you from bypassing self-control measures from other apps by disabling accessibility; Pair it with other apps for stronger control.

It uses shizuku (once) to grant the write secure settings permission, without root.

- Can use the OwnDroid API to prevent uninstalling/force stopping of those apps and itself. (OwnDroid can potentially be activated by Dhizuku without a factory reset)
- Ok, second part. Shizuku to grant the appear on top and usage data permissions for an app. (option to force enable shizuku permission in OwnDroid, cool.). Use the fork version of it that has the watchdog to keep it running after a reboot without root

Features:
- A delay, forces you to wait some (variable) seconds inside the app to disable or modify the settings to be weaker.
    - Hold finger on screen option 💔 
- Typing challenge (custom text/random text)
- Delay entry to other apps
- Protect the accessibility/draw over other apps/usage permission

**NOTES**: 
- You can still use ADB to shut it off (unless you disable it, that's an option in OwnDroid anyway)
- Was vibecoded with claude.
