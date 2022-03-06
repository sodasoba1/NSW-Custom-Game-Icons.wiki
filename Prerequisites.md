items recommended for this tutorial:

 * Nintendo Switch :video_game:
   * [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere) -CFW 
   * [switch-sys-tweak](https://gbatemp.net/threads/custom-game-icons-tutorial-and-sharing-hub-no-forwarders.574675/) -cfw sysmodule/homebrew 
   * [ftpd](https://github.com/mtheall/ftpd/releases/) -nro/homebrew 
   * [NXThemesInstaller](https://github.com/exelix11/SwitchThemeInjector/releases/) -nro/homebrew 
   * [Vertical/Horizontal Theme](https://github.com/hotshotz79/NX-Custom-Game-Icons) -NXTheme/homebrew theme file(s)
		* :arrow_right_hook: [my vertical themes](https://github.com/sodasoba1/nx-vertical-themes) -optional
   * [nx-titles-list-dumper](https://github.com/HamletDuFromage/nx-titles-list-dumper/releases) -nro/homebrew (*Pulled with nc-gix 1.3.0*)
 * PC :computer:
   * [NX-GIC](https://github.com/hotshotz79/NX-Game-Icon-Customizer) -Icon Repo & Transfer tool
     * :arrow_right_hook: FTP
	   > :left_speech_bubble:winSCP is bundled with NXGIC

	   >![titledump](<https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/.screenshots/nx-gic-rel.png>)
---

## atmosphere 0.19.0+ ##

Grab [switch-sys-tweak](https://github.com/p-sam/switch-sys-tweak/actions) - the latest build is usually in `AMS X.XX.X git pull`

this build can expire and if it's unavailable you can either build the nsp or request one on gbatemp or sometimes check
[16BitWonder-Git Repo](https://github.com/16BitWonder/switch-sys-tweak).

You need to rename the *[sys-tweak.nsp](https://github.com/p-sam/switch-sys-tweak/actions)* to `exefs.nsp`

Once you've done that setup this folder structure and contents on your SD card:
```
SDMC:/atmosphere/contents/00FF747765616BFF/flags/
                          │                └ boot2.flag
                          │ exefs.nsp
                          └ toolbox.json
```

`SDMC:/atmosphere/contents/00FF747765616BFF/toolbox.json`

```
{
  "name": "sys-tweak",
  "tid": "00FF747765616BFF",
  "requires_reboot": true
}
```
>`SDMC:/atmosphere/contents/00FF747765616BFF/flags/boot2.flag` -empty file

Alternatively have the toolbox.json & boot.flag pre setup *[here](https://github.com/sodasoba1/NSW-Custom-Game-Icons/raw/main/setup-00FF747765616BFF.zip)* just copy the contents to the `root` of your sd card `SDMC:/`
you will still need to download and to rename the *[sys-tweak.nsp](https://github.com/p-sam/switch-sys-tweak/actions)* to `exefs.nsp`
