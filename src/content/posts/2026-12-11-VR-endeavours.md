---
title: VR Endeavours on Arch (based) Linux
date: 2026-12-11
edit: 2026-12-16
description: My journey, struggles, and tips with VR on Linux.
tags: [Linux, VR, Gaming]
# draft: true
---

I have been running Arch Linux as my main system for a while now in essentially everything work-related, those being
mainly my laptops, but even my desktop - Aurora - has been running Arch-based Linux almost since I built it last year.
I haven't yet installed pure Arch on her, as I want to do it right and I have been putting it off for various reasons...
(Never touch a running system or smth)

Consequently, with a decently powered computer came the desire to finally at least _try_ "proper" PCVR[^PCVR]. So I
asked my
friend whether I could borrow her Valve Index Kit, and it went "downhill" from there. ^^' \
I currently have at my disposal: Index Headset + Controllers, 3 Base stations, and 8 Vive gen 3 trackers

[^PCVR]:
    PCVR: Virtual Reality on desktop platforms (PC - Personal Computer, typically Windows and Linux), i.e. not the
    (Android-based) Meta Quest and similar. The largest difference is the platform (Android vs desktop OS) and
    performance - a desktop GPU can render significantly more polygons and retain more entities in its (usually) larger
    VRAM.

## Getting it working

The first hiccup came straight away: SteamVR wouldn't work and was giving me an ominous `SteamVR fail (-203)` for which
I couldn't really find a solution. Like every proper Arch Linux user, I decided to reinstall, but (unfortunately) I also
decided to stick with EndeavourOS, which I had been running already. However! **I disabled the EndeavourOS defaults**
during install, and lo and behold, SteamVR now worked! (And many other things were more comfortable for me since I
didn't have to question whether I had changed a setting somewhere and forgot or if it came like that with EOS)

Hooray, hooray, I had VR!

## USB expansion cards

Well, it didn't take particularly long for me to want to try FBT[^FBT]. It started innocently with 3
borrowed trackers and their respective 3 dongles... no problem there, but then another friend (the one who lent me the
Index) found a really nice deal for used VR gear and got 6 trackers of her own. After a few weeks of trying to find the
time and energy to use them, and VR overall (the reason I originally had the Index - she got a second one as a part of
this deal), these 6 trackers ended up in my setup as well (attentive readers might have noticed that's 9 total, despite
me mentioning 8 before - one is sitting in its box with an occasional checkup for battery health). However, this
introduced an issue: I quite literally ran out of USB ports (basically used up all USB-As and one C on my motherboard).

So, after some consideration, I decided to get a relatively cheap PCIe USB expansion card from a massive online
electronics retailer in my country. It worked for a bit in my system and then stopped registering anything USB-related,
so I RMAd it and tried again, but the same issue appeared...I went through this process with roughly 4 cards as I
originally got 2, thinking I would utilise both of my free PCIe slots. I suspect the issue might have been the OC[^OC] I
put on my system (frankly, I wasn't easy on it, but I had tweaked it for stability when setting it up), but even with
the OC dropped, the cards just worked once or didn't work at all. Another possible cause could be issues related to AM5,
but I couldn't find solid info on this. So, following a bit of this back and forth, I got a more expensive card, which
has been happily purring along in my system since. (More expensive meaning it was about 18 Euro vs 6 Euro for the cheap
one)

[^FBT]: Full Body Tracking - the use of multiple trackers to project the movements of the whole body to a digital avatar

[^OC]: [Overclocking (Wikipedia)](https://en.wikipedia.org/wiki/Overclocking)

The **broken cards** were all **Axagon** branded (both 4-port models), the **functional** one ended up being the
**Inateck KTU3FR-4P**.

### Small VRChat tip (Pictures)

This whole post was deeply inspired by the [Linux VR Adventures Wiki](https://vronlinux.org/), and I wholeheartedly
recommend reading their stuff. \
This specific tangent is basically a re-interpretation
of [this article](https://vronlinux.org/docs/games/vrchat/pictures/).

The Pictures from VRC are by default stored in
`~/.steam/steam/steamapps/compatdata/438100/pfx/drive_c/users/steamuser/Pictures/VRChat`

You can link these to your default Pictures folder by creating a symlink in place of the default directory:

```bash
cp -r ~/.steam/steam/steamapps/compatdata/438100/pfx/drive_c/users/steamuser/Pictures/VRChat ~/Pictures/
rm -rI ~/.steam/steam/steamapps/compatdata/438100/pfx/drive_c/users/steamuser/Pictures/VRChat
ln -s ~/Pictures/VRChat ~/.steam/steam/steamapps/compatdata/438100/pfx/drive_c/users/steamuser/Pictures/VRChat
```

(Copy the files from the directory, delete the directory to prevent a conflict with the symlink, create the symlink)

## VTOL VR modding

At this point I had been eyeing [VTOL&nbsp;VR (Steam)](https://store.steampowered.com/app/667970/VTOL_VR/) for years, and when I
got the chance to try it, I jumped at it, and I loved it, but it got a bit boring somewhat quickly...that's when I
discovered the wonderful world of VTOL VR mods. The [F-22 (Steam Workshop)](https://en.wikipedia.org/wiki/Lockheed_Martin_F-22_Raptor) is
a long-time favourite of mine, so I was excited when I saw a _really nice_ model among the top mods.

Unfortunately, I couldn't get
the [VTOL&nbsp;VR Mod&nbsp;Loader (Steam)](https://store.steampowered.com/app/3018410/VTOL_VR_Mod_Loader/) working with my
install, so after a while I gave up. In my search for answers and solutions, I posted a question to the VTOL VR modding
Discord server. I got no answer then, but a few months later, a ping from the server appeared in my profile. Someone
(@mysticmia) figured out the solution and was kind enough to ping everyone who struggled with it!
Thank you!

The solution was as follows:

> I have a reasonably fresh install of arch. I managed to get it working by having:
>
> - VTOL&nbsp;VR&nbsp;Mod&nbsp;loader:
>   - Proton experimental
>   - No launch options
>   - Not on the beta branch
> - VTOL VR:
>   - Launch option: `WINEDLLOVERRIDES="winhttp=n,b" %command% --doorstop-enabled true`
>   - Proton: Default Steam one

For me, there was one more slight caveat: I had to **stop** the Mod Loader before launching VTOL VR from Steam - it
would then get auto-started by the game. \
Launching from the Mod Loader didn't work.

I'm hoping that by posting here, it will reach a few more people and potentially help someone indulge in this wonderful
game more.

### Mod Loader suddenly stopped working

After downloading some new mods, the game wouldn't load anything modded. Struggling for a while, I vaguely recalled
reading somewhere to stop everything, delete `doorstop_config.ini`, and start the Mod Loader to create it again. And
once again, it worked!

For me, the procedure ended up being:

1. Stop VTOL VR Mod Loader and VTOL&nbsp;VR
2. Delete `~/.local/share/Steam/steamapps/common/VTOL\ VR/doorstop_config.ini`
3. Start Mod Loader to recreate this file
4. (Optional) Change your config to your desires
5. Stop Mod Loader and launch VTOL VR (through Steam)

## Beat Saber modding

Yes, I like mods ^^' \
Anyhow, the most widely recommended version of Beat&nbsp;Saber for modding is 1.40.8, which traditionally you would
either
struggle with something like BSManager to make it install the desired version (I didn't succeed) or you would tell Steam
not to update your game unless told to do so... Well, turns out, you can just go to the Properties and Game Versions
(Library → Beat&nbsp;Saber → gear icon → Properties... → Game Versions & Betas) and select 1.40.8 there
(`legacy1.40.8_unity_2021.3.16f1`).

Versions aside, BSManager is a very nice tool in my opinion, allowing you to both search its online database and import
files, typically from the mod release artefacts on GitHub (I had ScoreSaber running like that on a different version).

## The standard IT fix

> Hello IT...have you tried turning it off and on again? \
> [The IT Crowd (YouTube)](https://www.youtube.com/watch?v=DPqdyoTpyEs)

Yeah, sometimes it's that simple, particularly quitting SteamVR and starting it again...

I hope this post helped at least a few souls with their VR struggles and search for solutions. May your base stations
never fall, and your tether cable never tangle :D \
Happy playing ^^

---
