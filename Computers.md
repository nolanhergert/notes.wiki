## Thunderbolt USB C Dock Thinkpad
USB devices would work on startup, but not on hot plug. Github copilot was able to run a bunch of commands and determine that Thunderbolt BIOS Assist Mode was the root cause. It *wrote the BIOS change* (since I'm running linux), and all I had to do was reboot the laptop! (and stop it since it was trying to prevent me from having to reboot the computer). All is well now!

## The Immigrant Story
Hosted on digital ocean. Backups / migration with Prime Mover

## Upgrading Storage on Dell Desktop
Or, Sankar's cursed Dell computer from Costco

He wanted more storage, more than the 1TB included. He bought the computer thinking that it would support another 3.5" sata drive as it says on the website. But ... there's visibly no place to put it. Maybe you need to buy some extra equipment, but apparently Dell doesn't normally sell it?

Ok, fine, just clone drive to the new M.2 drive. Except ... there's only one M.2 drive slot. So requires cloning to an external USB drive. Using Clonezilla isn't able to access the internal drive?! (maybe due to Secure Boot limitations). Sankar/Paty didn't want to turn that off temporarily, not sure what that would do.

Ok, fine, let's use the Dell Recovery tool to fresh install Windows to the new drive. It doesn't want to install to an external USB ssd. Ok, fine, give it a much slower flash drive to appease it. Boot the tool, it needs to download Windows still, and doesn't have driver support for Dell's own wifi chip, so need to directly connect it to ethernet. >.<

So, we tried the cloning tool included on the Dell Recovery image instead. This was able to clone to an external drive (and conveniently, it even resized the partitions to fit!). This "worked" but took a long time, I suspect because it kept accessing the flash drive for something. After installing the new drive into the computer, it turns out it refused to clone *from* an external drive to an internal drive. >.<

So, back to reinstalling Windows from scratch. This ended up being fine, I think. Just, again, took a while.

Man, quite frustrating.



## Should I get a newer laptop?
For:
8 years newer, better bluetooth and wifi, cpu, double ram, double storage (and NVMe), several hours battery life, better resolution (1080p), graphics doesn't require driver, can use two monitors, better audio, quiet fan. ~$200 for 4-year-old T14 from several sources, same as my current work laptop.

### Old laptop
  * Don't want to buy a 512GB sata ssd when I can get a better performance small nvme one.

Against:
  * Might need to buy a usb c switcher to use display. Can just switch it manually right now. Will it fit?
  * Old one is still fine in general. Just can't use for video editing easily, but not doing it in general.

Try out Chrome OS Flex? It seems like you can do normal ubuntu stuff like VSCode, etc. https://gist.github.com/JohnScience/12a28cb57c0c6e791ba3741dceeef584

## SMART Scan of Drive
Ubuntu: Just use Disks GUI

## Remote Keyboard
If on Windows, use Mouse Without Borders

Trying out old Macbook Pro laptop that I got for cheap. 

Barrier is the open source successor of Synergy.
  * https://github.com/debauchee/barrier/releases

How to reset OS X laptop:
  * Old style(s): https://apple.stackexchange.com/questions/363738/os-x-snow-leopard-wont-boot-into-recovery-mode-need-to-reset-admin-password/363745#363745
    * Cmd line magic that resets users
    * Download snow leopard from archive.org
  * New style, I think CMD + R at startup.

### Install linux on 32 bit Apple laptop
Need YUMI UEFI. Then install a 32-bit linux. 
  * Need to adjust the kernel boot options in the grub.cfg in the drive. Append nomodeset to the "nofloppy" on the line that boots the iso. Trying ubuntu for now, but their support for 32-bit is too old. Now for debian

### Barrier Software
Need to start /snap/bin/barrier

### OS X Snow Leopard
  * Compile latest openssl: http://techscienceinterest.blogspot.com/2010/12/compiling-openssl-on-mac-os-x-snow.html
  * Latest python that has binary installer is 3.7.4 or something.

### Just use a hardware thing?
Connector is 13mm, with 26 pins with .5mm spacing. QK-AK7 below might have the spacing, but doesn't have the proper width (although maybe can still use larger connector, not sure). And doesn't likely let you re-program the microcontroller to get backlight working? Maybe...


Keyboard tester: qk-ak7: https://www.aliexpress.com/item/4000943670751.html?src=google&memo1=freelisting&src=google&albch=shopping&acnt=708-803-3821&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=9765122064&albag=101238896618&trgt=1160925223909&crea=en4000943670751&netw=u&device=c&albpg=1160925223909&albpd=en4000943670751&gclid=CjwKCAjwoP6LBhBlEiwAvCcthOqWN0io5TrUJfqVvzTcBC15lW_eKqlpehWzq638f6XNppuBqsh_LBoCRuUQAvD_BwE&gclsrc=aw.ds&aff_fcid=8bc0f66231354002a44e6a163bc4e523-1635825482629-06639-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=8bc0f66231354002a44e6a163bc4e523-1635825482629-06639-UneMJZVf&terminal_id=8ee3dfae546145e18337e2979f1f23b8

There are more expensive ones too.

But won't have trackpad and still have to make case around it. We'll see long term.

## Vegas Pro
| Action | Shortcut |
|--------|----------|
| Pre-render | Select area, then Shift + B |
| Auto-Ripple | Ctrl+L |
| Split | s  | 

## Intel Optane
I was listening to Brendan Gregg talk about the future of performance technologies and he didn't have a lot of good stuff to say about Optane / 3D XPoint except it can scale to large storage sizes and might act as a good hard drive cache :) https://youtu.be/5nN1wjA_S30?t=1090

So, to defend that:
  * Cost: PMem needs to meet or beat DDR/Flash on price/(performance or size) to get large adoption. Not sure if it's there or not.
  * It won't beat DDR on latency and bandwidth, true. However, DDR loses info on <accidental> loss of power. Some companies will opt for a battery / supercapacitor / diesel generator and finish the cache flush, not sure how much that costs (apparently high enough to not require it for all NVDIMM platforms https://www.usenix.org/system/files/login/articles/login_summer17_07_rudoff.pdf), but it's a higher performance option. Others might opt for Optane, with enough comparable speed and persistence, but more annoying flush issues.
  * Close to DRAM performance at a higher density at a cheaper price point

At the end of the day, you *don't know* as a company if it will work out! You need large groups of people to risk a lot of money wisely to determine if it's worth doing! Otherwise, it won't get invented/done!



## Editing PDFs
Inserting pages is kind of ok with Linux tools (pdf shuffler). But requires you to have it in PDF format already.

The Mac Preview tool is very easy to use. However, do I want to keep around an older Mac laptop just for that?

## Secondary Screen Freeze after Sleep
https://superuser.com/questions/1437012/secondary-screen-freezes-after-sleep-on-win10 (kill Desktop Window Manager or restart). All issues go away.
