# Morse Koch Trainer 1.1

Learn to recognise Morse by ear on a **Baofeng UV-5R Mini** running [Open UV-5R Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini). Start with K and M, learn to answer without hesitation, then copy groups of characters as they arrive. Lessons run offline through the radio speaker.

[Quick guide with screenshots (PDF)](Morse-Koch-Trainer-1.1-Guide.pdf) · [Download the offline simulator](https://github.com/BorisTheSpidr/Morse-Koch-UV5R-Mini/raw/refs/heads/main/Morse-Koch-Trainer-1.1.html) · [What changed in 1.1](#what-changed-in-11)

<a href="https://megathelegend.github.io/Open-UV5R-Mini/remote.html?add=BorisTheSpidr/Morse-Koch-UV5R-Mini">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://megathelegend.github.io/Open-UV5R-Mini/img/add-apps-dark.svg">
    <img alt="Add app repository to Open UV-5R Mini" src="https://megathelegend.github.io/Open-UV5R-Mini/img/add-apps-light.svg" width="270" height="66">
  </picture>
</a>

![Home menu, K and M in Identify, the stage 15 Reflex keypad and the Progress screen](screens.png)

## Your first minute

1. Turn the volume down. Open **MENU → APPS → MORSE KOCH**. Press **1** or **MENU** to start a lesson.
2. Listen to K, then M. Press **✱** to hear the pair again. Press **MENU** when you are ready.
3. Listen to the whole sound. Press **1** for K or **2** for M. If you miss one, listen to the correct sound as the letter appears. There is no timer in Identify.
4. Follow the highlighted action with **MENU**. To pause, press **EXIT** back to the home screen. Press **EXIT** once more to save and close.

Already know some Morse? Press **2 → 3** at home, choose a stage with **UP/DN**, preview it with **✱** and confirm with **MENU**. For a single exercise, press **4** for **Free practice**. It records errors without advancing your lesson.

## Why start with just two sounds?

The **Koch method** starts with a small set of characters sent at the speed you want to hear. Listen for each rhythm as one sound. Once you can reliably copy the mix, add one character and keep the old ones in rotation. A common benchmark is 90% accuracy. This gives you time to recognise a letter before the next one arrives.

The trainer uses **25 WPM** for new installations. In Copy, the default **25/12 WPM** keeps each character at 25 words per minute and adds space between characters and groups. This is called Farnsworth spacing. If the stream feels too fast, reduce **EFF WPM** first.

## How a guided lesson works

A **stage** is the number of characters in your current set. A **step** is one of the four exercises below. The 15-minute clock measures active lesson time. Finish your current block when it runs out. You can resume later or start another session immediately.

| Step | What you do | When to move on |
| --- | --- | --- |
| 1 · Identify | Hear one character and select it at your own pace. | Get 8 out of 10 correct. This is a warm-up for timed work. |
| 2 · Reflex | Respond as soon as you recognise the sound. A replay counts as assisted. | Get 90% correct on the first hearing and 80% fast. With 20 signs, aim for 18 and 16 respectively. |
| 3 · Copy | Listen without pressing keys. Keep a short group in mind or write longer ones down. | After playback, press **MENU**, mark wrong or missing positions by number and confirm each group. Your marks guide review and difficulty. |
| 4 · Test 50 | Answer 50 single characters without replays. Use **=** to skip a sign. | Get at least 45/50 overall and 80% on the newest character. Select **ADD** with **MENU** to advance. |

The trainer may insert six review signs or repeat a step. Only the guided test offers a new character. A good self-marked Copy score alone cannot unlock one.

### From stage 11

Use the blue numbers as keys. For **K**, press **5**, then **2**. The first key stops the Reflex timer. You have three seconds for the second key. **EXIT** backs out of the group without restarting the clock. Positions stay fixed as new signs appear. A gold digit is a Morse character. Once unlocked, **0** takes one press.

### Read your progress

Open **2 · Progress**. The highlighted row is your current step. **LEFT 2/4** means two steps remain, including the highlighted one. The two lines below the list show the next target. Press **1** to continue, **2** for errors, **3** to change stage or **4** to review the last timed result when available.

**3 · Errors** on the home screen shows misses / attempts across stages. For example, **S 2/3** means you missed S twice in three tries. Use **UP/DN** and **✱** to hear a sign. Press **MENU** to practise difficult signs. When a confused pair is available, press **1** to practise the pair.

## Quick controls

| From home | Action |
| --- | --- |
| **1** | Start or resume the guided lesson. |
| **2** | Check progress. **2 → 0** shows a reset warning. **EXIT** cancels. **MENU** erases all training progress and error history. |
| **3** | Review errors across stages. |
| **4** | Choose Identify, Reflex, Copy, Copy CW or Test 50. Copy CW uses short radio exchanges such as CQ DX and QSL. |
| **5** | Browse the alphabet and play individual characters. |
| **6** | Open Setup. **6 → 9** changes the language. Choose the ARRL order (40 signs) or LCWO order (41) under Course. Changing course restarts at stage 2 and keeps per-sign history. |
| **7 / 8 / 9** | Open Copy, Reflex or Test 50 directly for free practice. |

Use **UP/DN** to move and **MENU** to select. In settings, **MENU** starts editing, **UP/DN** changes the value, **MENU** confirms and **EXIT** cancels the edit.

- **Reflex** - press **8**, then **2** to change the default 20 signs to 10, 30, 50 or 100.
- **Copy** - press **7**. Set **GROUPS** to 5, **MAX** to 5 and **LENGTH** to RANDOM for five groups of two to five signs. Choose **MINE** under LESSON to use your settings in guided practice, or leave **AUTO** on. Press **0** to start.
- **Language** - English, Spanish, German, Polish, Czech, Russian, Italian or French.

## Install or update

**Version 1.1 requires the 48 KiB app slot and app storage.** If your radio only supports 16 KiB, keep [version 1.0](https://github.com/BorisTheSpidr/Morse-Koch-UV5R-Mini/releases/tag/v1.0). The short radio name remains **MORSE KOCH** so the installer can match the existing app.

1. In desktop Chrome or Edge, use **Add app repository** above. Check **BorisTheSpidr** and confirm **Add**. Alternatively, paste this repository's URL into **Apps from other people** on the [Apps page](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps).
2. Connect your radio before building. Find **Morse Koch Trainer** and check **v1.1**. If a source selector appears, choose **BorisTheSpidr**.
3. Review the source and warning. Choose **Install** or **Update** and confirm on the radio. Keep power connected. Update 1.0 in place to carry over your stage and character history.
4. After restart, open **MENU → APPS → MORSE KOCH**. To try it on a computer, download the HTML simulator and open it locally. Its progress is separate from the radio.

**Radio audio** - The trainer mutes VFO audio while open, including in its menus. Exit to hear calls again. Exercises use local audio. If **PTT ON** appears, the normal transmit key remains active.

## What changed in 1.1

Guided sessions now connect untimed recognition, timed responses, continuous copy and a 50-sign test. The trainer remembers per-character mistakes, offers targeted review and keeps keypad positions stable. You can navigate with arrows or digits. Version 1.1 needs more app space than 1.0.

Built with the Open UV-5R Mini web toolchain for 1.0.25, 1.0.26 and 1.0.27. Earlier builds were tested on a physical UV-5R Mini. The final 1.1 build was verified in simulation.

By [@BorisTheSpidr](https://github.com/BorisTheSpidr). The [Koch lessons at Morse Code Master](https://morsecodemaster.com/en/lessons/koch/) inspired the exercises. The trainer uses the [Open UV-5R Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini) app API and the simulator uses its font. See the [upstream licence](Open-UV5R-Mini-LICENSE.md).

