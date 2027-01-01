MintChip Operating System

A custom, fully bootable operating system made by me
Hi! I'm an 11-year-old kid who likes programming, and earlier this week I started something I have been putting off for a very long time: building a fully working operating system. It's called MintChip OS—and yes, I came up with the name before discovering Linux Mint! :)
I used GRUB for the bootloader and am writing the OS in my own Python-like kernel language. I used Google Gemini to help with some of the low-level stuff, while writing a lot of it in ML (MintLang). I hope this project inspires you to make something yourself or just have fun with it! :)

Before You Use MintChip OS

If even the minor use of coding AIs or custom bootloaders annoys or upsets you, please click away and try making one yourself without any help.

Before You Add to MintChip OS

Feel free to remix and recreate my code, or learn how to code in ML (MintLang). I don't care what you do with this as long as you don't claim it as your own work or do inappropriate things with it.

Before You Boot MintChip OS

Boot this operating system in QEMU or use a VM. I honestly don't know how to convert this into a file that VMware or VirtualBox can boot yet, so you'll have to figure that out if you want to use those.

Before You Run Commands in MintChip OS

MintChip OS is backed by a Verified Boot feature (not fully finished yet) that checks the bootloader upon startup. If you change something and it boots you into lockdown, just run bootloader -reset.
If it bricks and sends you straight to recovery mode, please let me know! You can DM me about it on Discord here: https://discord.gg/2wWrFfqnV
(Warning: It also has many commands that will straight-up brick the whole thing.)

About MintRE (Recovery Mode)

Recovery mode was coded mainly by me in ML (MintLang). The Windows-style design was updated using Google Gemini because, for the life of me, I cannot make buttons.
Important: Using the reset command or choosing Reset in recovery will not rebuild the operating system—it completely wipes the virtual or physical drive for the installation of another operating system.

About MintChip

It is currently running in Ring 0, which is why it's just a command line and a few 32-bit kernels—there is no graphical shell yet.

All MintChip Commands

• help: Lists the available commands.
• clear: Clears the screen.
• reboot: If you don't know what this does, I advise you to read a book.
• system -spec: Also does what you think, but for those having an active brain fart or who have never seen a computer before, it shows the VM's or PC's hardware specifications.
• say -<message>: Prints whatever you type after the dash (for example, say -hello world outputs hello world).
• s-process /f: Stands for show-process /full—shows all tasks actively running.
• run -<pid|name>: Runs a task using a PID or name (currently kinda broken, and I'm not sure what commands work with it right now).
• kill -<pid|name>: Fun to use—closes a task using a PID or name. WARNING: Closing kernels will most likely cause a kernel panic and crash the OS.
• files: Shows all saved files.
• devmode -on: Gives you access to a few more dangerous commands.
• devmode -off: Removes Developer Mode access.
• bootloader -info: Shows bootloader information (not 100% sure if this one works yet).
• bootloader -reset: Resets the bootloader and possibly the PC. If it bricks, let me know on Discord!

DevMode Commands

The main one to talk about here is:
• K0-flipbits -<target>: Flips every 1 to 0 and every 0 to 1 in the specified drive, kernel, or file.
	• If you run it on the kernel, the OS will fail to boot.
	• Running it on files encrypts them, and running it again decrypts them back.
	• Example: K0-flipbits -drive -kernel (this instantly crashes and bricks the OS). You can replace drive or kernel with a filename—you only need to pass one target for it to run.

Security Commands (Not listed in help)


Command	Access	Description
cd \security
	Ring 0	Queries the security vault sector and reports Verified Boot state (security.status()).
cd \boot
	Ring 0	Inspects boot subsystem integrity and configuration.

Security Commands (Not listed in help)Export to Sheets

it says v.1 right now but its actually the 10nth version, ( v.01-v.1 )
