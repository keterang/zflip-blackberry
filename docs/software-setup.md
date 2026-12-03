# Software setup

Not documented on my phone yet. This is the plan, with what each source supports.

> [!IMPORTANT]
> Use only a phone you own, that is not reported lost or stolen, and that is signed out of the previous owner's accounts. Ask the seller to remove their accounts before you pay.

## 1. Get through first setup

My last photo shows a lock screen reading "Swipe left to unlock".

Options when the inner screen is dead:

| Option | Needs | Confidence |
|---|---|---|
| Cover screen alone | Setup to work there | Not confirmed for the Flip 7 |
| USB-C mouse or keyboard | An OTG adapter and something to look at | Not tested |
| [scrcpy](https://github.com/Genymobile/scrcpy) screen mirroring | USB debugging already enabled on the phone | **Source** |
| [scrcpy OTG mode](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md) | Only a USB cable; sends keyboard and mouse, shows no picture | **Source** |

Mirroring needs debugging turned on first, so on a phone whose screen died before that, it may not be available. OTG mode skips debugging, but you would be working blind unless the cover screen shows what you need. On Windows the project's FAQ warns that OTG can fail because of USB drivers.

## 2. Pair the keyboard

1. Switch the keyboard on and put it in pairing mode (see its manual; the key combination is not recorded).
2. Pair it under Bluetooth on the phone.
3. Set the physical keyboard layout.

## 3. Run apps on the cover screen

Samsung's route is Good Lock with the MultiStar module (**Source**):

1. Install Good Lock, then MultiStar.
2. In Settings, open Cover screen, then Widgets.
3. Under MultiStar, turn on the Good Lock Launcher widget.
4. Add the apps you want.

Expect some apps to fit this screen badly (**Inferred**). Note which ones work in the log of tests below.

## 4. Test list

- [ ] Type in a notes app
- [ ] Answer a call
- [ ] Reply to a message without the touch keyboard
- [ ] Charge phone and keyboard in the case
- [ ] Use the side buttons through the cutouts
- [ ] Check warmth after 30 minutes of video
