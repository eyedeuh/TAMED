<div align="center">

![TAMED](images/TAMED-banner.jpg)

# TAMED

![Release](https://img.shields.io/badge/release-v0.7.34%20beta-ff5fa2?style=for-the-badge&labelColor=555555)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-8a2be2?style=for-the-badge&labelColor=555555)
![Story mode](https://img.shields.io/badge/story%20mode-only-1b1b20?style=for-the-badge&labelColor=555555)

![GTA VI](https://img.shields.io/badge/GTA%20VI-1.0.2.1-1b1b20?style=for-the-badge&labelColor=555555)
![Tested on](https://img.shields.io/badge/tested%20on-Vodka%201.4.2-1b1b20?style=for-the-badge&labelColor=555555)
![ViceHook](https://img.shields.io/badge/needs-ViceHook-1b1b20?style=for-the-badge&labelColor=555555)

> *Every Leonida story needs someone waiting at home.*
>
> A dog riding shotgun. A cat on the porch. A black-market panther in the penthouse, because nothing says self-made like ignoring state wildlife laws.
> Call them, give orders and pick their coat from a **PETS** tab on the game's own weapon wheel. **No menus. No trainer.**

**[Download the latest release](../../releases/latest)**

<!-- TRAILER: replace images/trailer.jpg and the link below when the video is up -->
<!-- <a href="https://youtu.be/VIDEO_ID"><img src="images/trailer.jpg" width="90%" alt="Watch the TAMED trailer"></a> -->
<!-- **[Watch the trailer](https://youtu.be/VIDEO_ID)** -->

</div>

---

<div align="center">

## WHAT'S NEW IN 0.7.34

</div>

✣ **Map marker:** your pet shows on the map with its own name, and the marker hides while you're in a car  
✣ **Has your back:** on foot, your pet attacks anyone fighting you  
✣ **The game's own sounds:** selecting on the PETS tab plays the wheel's own select sound  

---

<div align="center">

## WHAT'S IN TAMED

</div>

✣ **A PETS tab on the wheel:** right next to Weapons and Items. It looks, sounds and moves like the game's own tabs, with your own keybinds.  
✣ **72 animals in 7 classes:** Dogs, Cats, Big Cats, Reptiles, Wild, Primates and Farm. Hover a class and press the wheel's previous and next buttons to flip through its breeds.  
✣ **Commands:** Come, Stay, Sit, Fetch, Attack and Dismiss.  
✣ **Tricks:** Lie Down, Beg, Roll Over, Play, Howl, Hind Legs and Nap.  
✣ **Coats:** each breed keeps the coat you pick for it, or let the game pick a new one each time.  
✣ **Ride along:** your pet jumps in when you drive off and takes a free seat.  
✣ **Protected:** your pet can't be hurt, unless you turn that off.  
✣ **Your pet's name:** shown on the wheel, on the map and in the game's own notifications.  
✣ **On your map:** a marker follows your pet with its name on it, and hides while you're driving.  
✣ **Has your back:** in a fight, your pet goes after anyone who comes at you.  
✣ **Plays nice:** runs on its own, and shares the wheel with other mods that add their own tabs.

---

<div align="center">

## SCREENSHOTS

<img src="images/showcase.jpg" width="90%" alt="The PETS tab: commands, and picking an animal by class">

<img src="images/ride-along.jpg" width="90%" alt="A German Shepherd riding shotgun">

## IN MOTION

<img src="images/wheel-commands.gif" width="40%" alt="Giving commands from the PETS tab"> <img src="images/wheel-pet-options.gif" width="40%" alt="Pet Options on the PETS tab">

<img src="images/fetch.gif" width="40%" alt="Fetch"> <img src="images/attack.gif" width="40%" alt="Attack">

<!-- MORE: drop new pictures into images/ and add them here -->

</div>

---

<div align="center">

## REQUIREMENTS

</div>

✣ GTA VI **1.0.2.1** on PC, with **ViceHook** loaded  
✣ Tested on **Vodka 1.4.2**  
✣ Does nothing on other game builds

---

<div align="center">

## INSTALLATION

</div>

> [!WARNING]
> Back up your saves first. TAMED doesn't touch your save, but it's a beta.

### Vodka

1. **Close the game.**
2. Copy **`TAMED.asi`** into your Vodka folder's `mods\`.
3. Copy the **`TAMED`** folder into the same `mods\`, so you end up with `mods\TAMED\icons\`.
4. Start the game, open the weapon wheel and go to the **PETS** tab.

### LARP

1. **Close the game.**
2. Copy **`TAMED.asi`** into your LARP folder's `bin\mods\`.
3. Copy the **`TAMED`** folder into your LARP folder's `mods\`, so you end up with `mods\TAMED\icons\`.
4. Start the game, open the weapon wheel and go to the **PETS** tab.

✣ **Update:** close the game and copy the new files over the old ones. Your pet, its name and its coats stay.  
✣ **Uninstall:** close the game and delete `TAMED.asi` and the `TAMED` folder.

---

<div align="center">

## HOW TO USE IT

</div>

✣ **Open the wheel** and switch to **PETS** the same way you switch to Items.  
✣ **First time:** pick **Call** and your pet comes running.  
✣ **Change animal:** Pet Options, then Animal. Hover a class, flip through its breeds with previous and next, then select.  
✣ **Change coat:** Pet Options, then Coat.  
✣ **Send them home:** Dismiss.

---

<div align="center">

## SETTINGS

</div>

Everything lives in `mods\TAMED\settings.ini`. It's made the first time you play. Edit it with the game closed. `map_marker` and `defend` aren't in the file until you add them.

| Setting | What it does | Default |
| --- | --- | --- |
| `name` | Your pet's name | `Buddy` |
| `breed` | Which animal (the full list is in the file) | *Labrador Retriever* |
| `coat` | The coat (0 = the game picks each time) | `0` |
| `invincible` | Nothing hurts your pet | `1` |
| `ride_along` | Your pet comes along when you drive off | `1` |
| `back_seat` | Your pet takes a free seat in the car | `1` |
| `car_adjust` | Where your pet sits in a car: side, forward, up (meters) | `0, 0, 0` |
| `map_marker` | Your pet's marker on the map (0 = off) | `1` |
| `defend` | Your pet attacks anyone fighting you (0 = off) | `1` |
| `extra_sounds` | TAMED's own select and tab sounds instead of the game's | `0` |

✣ **Quick commands:** type one into `mods\TAMED\command.txt` and save. It runs within a second, game open. The list is at the top of the file (`name Shadow`, `coat 3`, `car up`...).

---

<div align="center">

## KNOWN ISSUES

</div>

✣ **Other wheel mods:** a mod that takes over the whole weapon wheel without sharing it can hide the PETS tab.  
✣ **Other setups:** tested on Vodka 1.4.2 only.

---

<div align="center">

## FOUND A BUG?

Open an [issue](../../issues) and attach `logs\veil_pets.log` from your Vodka or LARP folder.  
It records what TAMED did, so it usually shows exactly what happened.

---

Made by **eyedeuh** (Veil Studios).

</div>

---

<div align="center">

## CREDITS

</div>

✣ **The Fight-Club-GTA6 plugin's notes:** the fix that stands an animal up straight.  
✣ **ViceHook:** the script host TAMED runs on.  
✣ **BBC Mods:** where the game's menu sound call lives (read for facts only, no code used).

Full license text is in `LICENSE.md`.

<div align="center">

Do not re-upload, redistribute, or reuse any part of this mod without permission.

TAMED is a single player mod. It includes no game files and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

**veil studios by eyedeuh**

</div>
