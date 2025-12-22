# ThinkPad T495 Personal Configuration for GNU/Linux

The goal of this repository is to provide useful information about how to configure your ThinkPad T495 on Linux the best way. Unfortunately, the OOB experience on Linux with the T495 is not so ready. On Ubuntu 25.10 (the distro I'm currently using) I actually encountered the following issues:

- Bad touchpad sensivity (not related to the pointer)
- Bad audio equalization

A detailed description about how to fix these issues is available below.

## Touchpad

T495's touchpad supports SMBus for high refresh rates and precision. Unfortunately, the protocol is perfectly supported on Windows but not on Linux. So, to make the touchpad working, Linux fallbacks to PS/2 mode. However, sensivity doesn't work very well without some tuning to **libinput** configuration.

Download the `local-overrides.quirks` file and put it into the `/etc/libinput` directory (create it if it's not available).

## Audio

Standard equalization is very bad on Linux, it looks like you're making a phone call. Luckily, thanks to JackHack96's EasyEffects presets, I've found ad optimal configuration for this notebook. All you have to do is:

1. Download EasyEffects for your distro
2. Import the preset and make sure EasyEffects starts at boot.

## Almost done

If I'll find other issues with this laptop on Linux, I will be glad to share any fixes if possibile.

## Credits

JackHack97's EasyEffects presets: https://github.com/JackHack96/EasyEffects-Presets