# Class Device Check (UPRIO take-home)

**Live demo:** https://lakshmi-bhavanii.github.io/class-device-check/

A single-file web app (plain HTML, CSS and JavaScript, no backend) that checks a camera, microphone and speakers before class and guides the user through fixes.

## How to run locally
1. Download `index.html`.
2. Serve it and open it in your browser, for example:
   - In VS Code, right-click `index.html` and choose "Open with Live Server", or
   - Run `python -m http.server 8000` in the folder and open http://localhost:8000

Camera access needs HTTPS or localhost. Tip: do not just double-click the file. Opened that way (`file://`), the browser does not remember a Block choice, so the permission status and the diagnosis can be wrong.

## What it does
- Detects browser and OS, shows camera and microphone permission state
- Asks for access only when the button is clicked; live camera preview; microphone level bar; speaker test
- Camera and microphone switching; final "Ready for class" or "Issues found"
- Troubleshooting guide with steps chosen from the detected browser, OS, permission state and error type, a "Did that fix it?" question after each step, and a "Copy diagnostics for support" button
- Scenarios handled: Block clicked, OS block, device in use, no device, prompt closed, plain HTTP
- The speaker test plays `my-sound.mp3` if that file is next to `index.html`; otherwise it plays a built-in beep

## Tested on
- Microsoft Edge 158 on Windows
- Google Chrome 159 on Windows

Scenarios tested: happy path, Block clicked, permission box closed, speaker test answered "No", switching devices.

Not tested: OS-level block, device in use (another app), no camera or microphone connected, and plain HTTP. Those paths are written from documented browser behaviour but were not tested on my machine.

## Known limitations
- Firefox and Safari report permissions differently, so there the app cannot always tell "Block clicked" from "box closed" and shows combined steps. They were not tested.
- OS block versus browser block is guessed from the error message and permission state; it can be wrong.
- OS block versus device in use cannot always be told apart; some browsers report both with the same error.
- Opened by double-click (`file://`), the browser does not remember a Block choice, so I tested through localhost.
- If the user ignores the permission box, the page keeps waiting; there is no timeout.
- If a device is unplugged after the check, the result does not update.
- Speaker selection is not supported (only the system default output is tested).
- Diagnostics are copied by the user and pasted by hand; nothing is sent automatically.
- The browser's own permission pop-up does not appear in the screen recording (a recorder limitation).

## How I used AI
I used Claude for this assignment. It wrote the first full version of the app and I rebuilt the main features step by step in a separate file: camera preview, permission status, microphone meter, speaker test, and error diagnosis.

My own work:
- Ran the app in Edge and Chrome on Windows and tested the Block, closed-box and speaker "No" scenarios.
- Found that opening the file by double-click (`file://`) does not remember a Block choice, so I tested through localhost.
- Redesigned the look: colour theme, background and layout.
- Changed the speaker test sound and made it fall back to a beep.
- Wrote the README and the known limitations.

Example prompts I sent:
- "Help me building the web app using the given file"
- "What if the sound which i have taken from the web won't work? So, include the beep sound incase the org sound won't work"
