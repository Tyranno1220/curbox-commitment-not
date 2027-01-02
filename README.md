# What is this NOT?
It's NOT a feature-packed app blocker. It just works alongside your own app blockers and makes it harder for you to disable them by turning off their permissions, resetting them or uninstalling them. 

# What is this?

It is a less lengthy (in duration) commitment lock than [curbox](https://curbox.app/docs/reducers/commitment-lock/)'s. To disable it, wait the delay.


What can it do?

- Protect the apps for your self-control such as accessibility permission
    - Can use the OwnDroid API to:
        - Stop clearing of data/uninstalling protected apps
        - Stop changing date/time settings
        - Stop changing the DNS
        - Disable safe mode
    - Shizuku to keep on the appear on top and usage data permissions for an app. With the [thedjchi's shizuku fork](https://github.com/thedjchi/Shizuku) can use the API to restart after it gets stopped
    - It uses shizuku (once) to grant the write secure settings permission, without root. This keeps accessibility on.
- Ensure you don't bail out during bedtime
    - Temporarily suspend apps for bedtime 
  
A delay forces you to wait some (variable) seconds inside the app to disable or modify the settings to be weaker, or to delay entry to a specific app/activity.
- Waiting challenge
    - Hold finger on screen option 💔, and you can make it move about to be more annoying
    - Different delays for different apps
- Typing challenge (custom text/random text)
    - Happens before the waiting challenge and adds just a bit more friction
- Leaving the screen resets your progress on the challenges
- Bypass mode lets you get used to your delays while leaving a quick way out
  
**NOTES**: 
- OwnDroid can potentially be activated by Dhizuku without a factory reset
- Was vibecoded with claude
- Tested on samsung galaxy S23 ultra, android 17.
