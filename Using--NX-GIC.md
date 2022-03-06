if you haven't already downloaded [NX-GIC](https://github.com/hotshotz79/NX-Game-Icon-Customizer) do that now and we will begin the next step.

When you first launch the program you will need to ```scan``` so you can pull the icon repos, there is also an offline method but I won't be going into that here.

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nx-gic.png>)
>:left_speech_bubble: this part will take a while as it's grabbing 4500+ icons

Now lets setup the switch ip for ftp transfers 
>`File > Settings`
>
> ![ip](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/settings.jpg>)

put your switch ip into the box

> ![ip](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/ip.jpg>)
>
>:left_speech_bubble:If you are unsure what your switch IP is open up FTPD on your switch, this is also the next step.

open FTPD on your switch from the hbmenu and input the switch ip shown in ftpd into the FTP selection in nx-gic
![ftpd](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nxftpd.jpg>)

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/ftpd1.jpg>)
>:left_speech_bubble: port number isn't required but must be set to `5000` which is the default port for ftpd


with ftpd running in nx-gic goto 

 ## NX Title List Dumper ##

>`Title IDs > Install NX Title List Dumper (NRO)`
>
>![nxgic-tid](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nx-gic-tid.jpg>)

Follow the instructions on the popup.

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/popup1.jpg>)
>:left_speech_bubble: Our Switch IP Should Be here.
hit `yes` and the process will begin

>
>if you want to install manually hit `no` and you'll be taken to [nx-titles-list-dumper](https://github.com/HamletDuFromage/nx-titles-list-dumper/releases) download the and place the .nro into `SD:/switch/`

![yes](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/yes.jpg>)

hit `yes` you will get a popup 

>![yes-popup](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/yes2.jpg>)
>
>:left_speech_bubble: I will Details these steps below

once the nro is transferred  load nx-titles-list-dumper from hbmenu

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nxtitledump.jpg>)

>nx-titles-list-dumper
>
>![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nxtitledump2.jpg>)
>
>press `[A]` to dump your installed title IDs
>
>into `SD:/titles.csv` once it's `done` 
>
>press `[+]` to exit

once `SD:/titles.csv` is dumped, open ftpd from the hbmenu again

![ftpd](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nxftpd.jpg>)

and hit `ok` in NX-GIC

![ftpd](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/ok.jpg>)

>:no_entry: :arrow_down_small: *NOTICE* :arrow_down_small: :no_entry:
>
>if the ftp transfer of `titles.csv` fails (mine unfortunately does)
>place `titles.csv` from the `root` of your SD card into the same folder as `NX-Game Icon Customizer.exe` 
>
>![ftpd](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/yes3.jpg>)
>
>:no_entry: :arrow_up_small: NOTICE :arrow_up_small: :no_entry:

![cvs-complete](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/done2.jpg>)



 
Transferring
---

when you are happy with your chosen icon(s) click `transfer`

>FTPD should be open on your switch
>
>![ftpd](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nxftpd.jpg>)

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nx-gic5.png>)

click ```upload``` and you'll see the switch recieve the files, they're automatically transferred to the correct folders based off the titleID
in `SD:/atmosphere/contents/[titleid]/icon.jpg`

![nxgic](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/ftpd2.jpg>)

once you've finished transferring you can close ftpd 

>You may need to reboot for icons to refresh

Recommended transfer method
---

I recommend using the ftp method over mtp as i personally find ftp to be faster, especially when you are bulk transferring custom icons, so that's the method I will be outlining in this tutorial.

Firstly grab [ftpd.nro](https://github.com/mtheall/ftpd/releases/) & if you plan on using a custom switch theme grab [NXThemesInstaller.nro](https://github.com/exelix11/SwitchThemeInjector/releases/download/v-4.6/NXThemesInstaller.nro) and place the nro(s) into `SD:/switch/` both of these are available on the _homebrew appstore!_

![AppStore](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/appstore.jpg>)