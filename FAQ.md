# Frequently Asked Questions
[1. Remote Access (SSH) What is the initial account information?](#https://github.com/gigagenieVietnamese/gigagenieDOC/wiki/FAQ/_edit#1-remote-access-ssh-what-is-the-initial-account-information)

[2. I am having trouble installing the sound driver if it is not the OS image provided by the developer portal.](#https://github.com/gigagenieVietnamese/gigagenieDOC/wiki/FAQ/_edit#2-i-am-having-trouble-installing-the-sound-driver-if-it-is-not-the-os-image-provided-by-the-developer-portal)

[3. SPEAKER output is small.](#https://github.com/gigagenieVietnamese/gigagenieDOC/wiki/FAQ/_edit#3-speaker-output-is-small)

[4. What programs burn an OS image to an SD card?](https://github.com/gigagenieVietnamese/gigagenieDOC/wiki/FAQ/_edit#4-what-programs-burn-an-os-image-to-an-sd-card)

[5. What are the currently supported raspberry pie boards?](#https://github.com/gigagenieVietnamese/gigagenieDOC/wiki/FAQ/_edit#5-what-are-the-officially-supported-raspberry-pie-boards)
***
## 1. Remote Access (SSH) What is the initial account information?
* Raspberry Pie is set to the same initial password.
* ID: pi
* PW: raspberry
***
## 2. I am having trouble installing the sound driver if it is not the OS image provided by the developer portal.
* If you install a sound driver from a version other than the kernel version provided by the developer portal, compatibility issues may arise.
* Future versions of the Linux kernel will also be supported through firmware updates.
***
## 3. SPEAKER output is small.
* If the sound output from the speaker is noticeably small,
* We will add speaker volume expansion function through AI MAKERS KIT firmware update.
* You can set the volume by entering the alsamixer command on the console (default volume setting: 50%, bulk up [k], volume down [j]).
***
## 4. What programs burn an OS image to an SD card?
* We recommend two programs depending on the operating system.
* Mac OS
> Etcher Program (https://etcher.io/)
* Windows
> Win32Disk program (https://sourceforge.net/projects/win32diskimager/)
***
## 5. What are the officially supported raspberry pie boards?
* The currently supported raspberry pie board is a raspberry pie 3 B model.