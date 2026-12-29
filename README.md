# Morse Koch Trainer 1.2

Practise receiving Morse code by ear on a **Baofeng UV-5R Mini** running [Open UV-5R Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini). Start with K and M, learn to recognise each sound quickly, then copy groups at a steady pace. Lessons run offline through the radio speaker.

[Quick guide with screenshots (PDF)](Morse-Koch-Trainer-1.2-Guide.pdf) · [Download the offline simulator](https://github.com/BorisTheSpidr/Morse-Koch-UV5R-Mini/raw/refs/heads/main/Morse-Koch-Trainer-1.2.html) · [Release history](https://github.com/BorisTheSpidr/Morse-Koch-UV5R-Mini/releases)

<a href="https://megathelegend.github.io/Open-UV5R-Mini/remote.html?add=BorisTheSpidr/Morse-Koch-UV5R-Mini">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://megathelegend.github.io/Open-UV5R-Mini/img/add-apps-dark.svg">
    <img alt="Add app repository to Open UV-5R Mini" src="https://megathelegend.github.io/Open-UV5R-Mini/img/add-apps-light.svg" width="270" height="66">
  </picture>
</a>

![Morse Koch Trainer 1.2 on the simulated radio display. The home menu has numbered rows. Progress, Reflex setup and the results screen use highlighted actions.](screens.png)

## What's new in 1.2

- **Smoother scrolling.** Moving the highlight updates the parts of the display that changed. This reduces flicker in Progress, Errors, Setup, the alphabet and exercise menus.
- **Digits match the screen.** A number beside a row is a shortcut. For actions without a number, including **Continue**, **Start**, **Last**, **Errors** and **Reset**, move with **UP/DN** and press **MENU**. An unassigned digit does nothing.
- **Free practice has all the drills.** The old home shortcuts 7, 8 and 9 are gone. Use **4 then 3** for Copy, **4 then 2** for Reflex or **4 then 5** for Test 50. Answer keys and Copy marking still work as before.

## Install or update

You need Open UV-5R Mini **1.0.25 or later**, external app storage and the **48 KiB app slot**. If your radio only has a 16 KiB slot, use [version 1.0](https://github.com/BorisTheSpidr/Morse-Koch-UV5R-Mini/releases/tag/v1.0).

1. In desktop Chrome or Edge, open the [Apps page](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps) and connect your radio. Find **Morse Koch Trainer**.
2. If the catalogue still shows 1.1, use **Add app repository** above. Check the owner **BorisTheSpidr** and confirm **Add**. On the app card, choose the source showing **v1.2**.
3. Review the warning and choose **Update** or **Install**. Confirm on the radio and keep power connected. Update **MORSE KOCH** in place to keep your progress. The test app **KOCH DEV** has its own separate history.
4. Turn the volume down and open **MENU → APPS → MORSE KOCH**. The app mutes VFO audio in exercises and menus. Exit to hear calls again. If **PTT ON** appears, the transmit key remains active.

To try the trainer on a computer, download the HTML simulator and open it locally. Press **Enter** for MENU, **Esc** for EXIT and **Space** to replay where allowed. Browser practice stays separate from the radio.

## Your first lesson

1. Press **1** or **MENU** at home. Listen to K, then M. Press **✱** to repeat the pair. Press **MENU** when ready.
2. Listen for the whole rhythm. Press **1** for K or **2** for M. Take your time in Identify. After a mistake, listen again while looking at the correct letter.
3. Follow the highlighted action with **MENU**. To pause, press **EXIT** back to the main menu. Press **EXIT** again to save and close.

Already know some Morse? Open **2 · Progress**, highlight **Set stage** with **UP/DN** and press **MENU**. Browse with **UP/DN**, preview the sounds with **✱** and press **MENU** to confirm. **EXIT** cancels. Changing stage restarts the guided steps at that stage and keeps your per-character history.

## Why start with two sounds?

The **Koch method** starts with a small set of characters sent at a useful listening speed. Learn each rhythm as one sound. Once you can copy the mix reliably, add one new character and keep practising the earlier ones. This helps you recognise a letter before the next one arrives, without counting dits and dahs.

New installations start at **25 WPM**. In Copy, **25/12 WPM** keeps individual characters at 25 words per minute and adds space between characters and groups. This is called **Farnsworth spacing**. If you need more time, reduce **EFF WPM** first.

## How to advance

A **stage** is the number of characters in your set. Each stage has four main **steps**. The 15-minute timer counts active lesson time. Finish your current block when time runs out. You can resume later or start another session immediately.

| Step | What to do | Target |
| --- | --- | --- |
| Identify | Hear one character and select it at your own pace. | Get 8 out of 10 correct. |
| Reflex | Respond as soon as you recognise the rhythm. A replay counts as assisted. | Get 90% correct on the first hearing and 80% fast. For 20 signs, aim for 18 correct and 16 fast. |
| Copy | Listen without pressing keys. Keep a short group in mind or write longer ones down. | After playback, press **MENU**, mark wrong or missing positions by number and confirm each group. Your marks guide practice. |
| Test 50 | Answer 50 individual signs without replays. Use **=** to skip one. | Get at least 45/50 overall and 80% on the newest sign. Select **Add** with **MENU** to learn the next sign. |

The trainer may insert six review signs or repeat a step. Only a guided test can unlock the next character. **Free practice** records your mistakes without advancing the lesson.

### From stage 11

Use the blue numbers as keys. For **K**, press **5**, then **2**. The first key stops the Reflex timer. You have three seconds for the second key. **EXIT** backs out of the group without restarting the clock. Positions stay fixed as new signs appear. A gold digit is a Morse character. Once unlocked, **0** takes one press.

### Read your progress

Open **2 · Progress**. The highlighted step is the one you are working on. **LEFT 2/4** means two main steps remain, including the current one. The lines below show the next target. Use **UP/DN** to choose an action and **MENU** to confirm. **Last** appears after a timed exercise. **Reset** opens a warning. **EXIT** cancels it. **MENU** at the warning erases all lesson progress, scores and error history, keeping your settings.

Open **3 · Errors** to see misses and attempts across stages. For example, **S 2/3** means you missed S twice in three tries. Browse with **UP/DN** and press **✱** to hear a sign. Press **MENU** to practise difficult signs. If **Pairs** is available, highlight it and press **MENU** to practise signs you confuse.

## Practice and settings

| From home | Where it takes you |
| --- | --- |
| **1** | Start or resume the guided lesson. |
| **2** | Check progress, set a stage or review your last timed result. |
| **3** | Review error history and practise difficult signs. |
| **4** | Choose **1** Identify, **2** Reflex, **3** Copy, **4** Copy CW or **5** Test 50. Copy CW uses short radio expressions such as CQ DX and QSL. |
| **5** | Browse the alphabet and listen to individual signs. |
| **6** | Open Setup. Use **9** for language. Course selects the ARRL order (40 signs) or LCWO order (41). Changing course restarts at stage 2 and keeps per-sign history. |

Move with **UP/DN**. Press **MENU** to edit a setting, **UP/DN** to change it and **MENU** to confirm. **EXIT** cancels the edit. A digit opens the matching numbered setting directly.

- **Reflex** - from home, press **4 then 2**. Select row **2** to change the default 20 signs to 10, 30, 50 or 100. Confirm, highlight **Start** and press **MENU**.
- **Copy** - press **4 then 3**. Set **Groups** to 5, **Max** to 5 and **Length** to Random for five groups of two to five signs. Under **Lesson**, choose **Mine** to use these settings in guided practice or leave **Auto** on. Highlight **Start** and press **MENU**.
- **Language** - press **6 then 9** for English, Spanish, German, Polish, Czech, Russian, Italian or French.

## Credits and testing

By [@BorisTheSpidr](https://github.com/BorisTheSpidr). The [Koch lessons at Morse Code Master](https://morsecodemaster.com/en/lessons/koch/) inspired the exercises. The trainer uses the [Open UV-5R Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini) app API and the simulator uses its font. See the [upstream licence](Open-UV5R-Mini-LICENSE.md).

The author tested the 1.2 controls on a physical UV-5R Mini. The release was built for firmware 1.0.25, 1.0.26, 1.0.27 and 1.0.28. Simulator checks cover all eight interface languages and updates from 1.1.
