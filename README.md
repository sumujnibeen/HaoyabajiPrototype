# HaoyaBaji: Prototype Demo

**Hands-free computer control.** HaoyaBaji is a computer-vision system that lets you move the mouse cursor and click using hand gestures or eye movement, with no mouse touch.

The name comes from the Bangla word "হাওয়াবাজি" (*haoyabaji*).

> This folder holds an interactive **prototype demo**: a single web page that simulates the HaoyaBaji app on a desktop. The camera and hand tracking are simulated, and your mouse stands in for the index finger or the gaze. The real app (Python, reads your camera) is a separate project.

## Why

Does a computer have to be controlled only with a mouse and keyboard? HaoyaBaji is an experiment that says no.

It is useful when:
- using a mouse is uncomfortable or not possible;
- your hands are busy or far from the desk (presenting, teaching, working from bed);
- you want to control a PC without extra hardware. A laptop or phone camera is enough.

## Modes

| Mode | Cursor | Left click | Right click |
|---|---|---|---|
| **Hand** | Index finger | Thumb + ring finger pinch | Thumb + pinky pinch |
| **Hand + Eye** | Eye movement | Thumb + ring finger pinch | Thumb + pinky pinch |

**Switching modes:** hold a thumb + index pinch for **3 seconds**. A progress bar fills at the bottom of the camera view. Release early to cancel. The cursor stays still while you hold this gesture.

**Click feedback:** when a click is detected, the camera card and the hand points turn a darker blue for a moment.

## Try the demo

1. Open `haoyabaji-demo.html` in any modern browser. No install, no server, no camera permission.
2. Press **Start Session**.
3. Move the mouse. It acts as your index finger (Hand mode) or your gaze (Eye mode).
4. Use the gestures below.

| Gesture | Keyboard | Mouse | On-screen button |
|---|---|---|---|
| Thumb + ring pinch (left click) | `1` | Left button | Thumb + ring |
| Thumb + pinky pinch (right click) | `2` | Right button | Thumb + pinky |
| Thumb + index pinch (switch mode, hold 3 s) | `3` | none | Thumb + index, 3 s |

Things to try:
- Left-click the **Control Panel** icon to select it.
- Right-click the desktop to open the context menu, then left-click an item.
- Left-click **What is HaoyaBaji** to open a text file about the project. Click its ✕ to close it.
- Hold `3` for three seconds to switch between HAND and EYE.
- Press the ✕ on the HaoyaBaji window to end the session.
- **Hide Points** hides or shows the tracking points.

## What is simulated

| Real app | In this demo |
|---|---|
| Webcam or phone camera | A drawn scene |
| MediaPipe hand and face landmarks | A drawn hand skeleton and eyes that follow your mouse |
| Gestures detected from the camera | Keys, mouse buttons or on-screen buttons |
| Eye tracking moves the cursor | The mouse moves it, with extra smoothing in Eye mode |
| Controls your real mouse | Controls a virtual cursor inside the page |

The demo cannot show tracking accuracy, lighting problems, camera latency or how gestures feel on a real hand. Those need the real app.

## How the real app works

```
Camera → hand / face landmarks → gesture detection → standard event
       → event bus → action manager → mouse action
```

Hand and eye input produce the same events, so a pinch click works in either mode. The project is split into modules: `devices` (cameras), `inputs` (hand, eye), `core` (events), `actions` (mouse, keyboard) and `ui`.

Built with Python, OpenCV, MediaPipe, PySide6 and pyautogui.

## Sister project: Watson

Watson is a voice-controlled computer assistant from the same course. It finds and opens files and folders by voice and navigates PDF and PowerPoint files. Two products, two approaches to touchless PC control.

## Links

- Repository: *add link*
- Live demo: *add link*

## Team: Three Musketeers

CSE 3204: Software Engineering Lab, Department of CSE, Kishoreganj University

| Name | Roll |
|---|---|
| Pronomita Ghosh | 010 |
| Sadia Islam Eva | 029 |
| Shafiul Mujnibeen | 030 |
