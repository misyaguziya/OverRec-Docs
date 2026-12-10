---
sidebar_position: 5
title: Customizing
description: Arrange the buttons on your wrist panel, change its position and size, and choose your controller bindings.
---

# Customizing

## Home screen layout {#home-layout}

Open **“VR controls” → “Home screen layout”** in the PC settings. The preview lets you arrange and resize the buttons you use with OBS. When you choose NVIDIA App as your recorder, the wrist panel uses its dedicated NVIDIA App layout.

![“VR controls” → “Home screen layout” in the PC settings, with a preview to drag buttons on](./img/settings-vr.png)

- **Move or resize a button.** Drag the button to move it on the 6×6 grid. Drag an edge or corner to resize it. Buttons in the way move into an open space.
- **Remove or add a button.** Point at a button and click “×” to remove it. Under “Add a button”, choose a control such as “+ Pause” to place it on the panel. If you run out of room, remove another button or make one smaller first.
- **Undo a change.** Choose “Undo” or press Ctrl+Z to return to the previous layout. Choose “Back to the default” to restore the entire starting layout.

### Add scene and source buttons {#obs-buttons}

Connect OverRec to OBS, then find **“Add from OBS”** in “Home screen layout”.

| Button to add | How to choose and use it |
|---|---|
| Switch to a scene | Choose “+ Scene…” and select a scene by name. Press its button on your wrist to switch to that scene. The current scene shows “On air”. |
| Show or hide a source | Choose “+ Source…” and select the source under its scene name. Each press on your wrist switches the source between “Shown” and “Hidden”. You can select sources at the top level of a scene. Sources inside a group cannot be selected here. |

![A home screen with scene and source buttons. The current scene shows “On air” and a removed source shows “Not found”](./img/panel-targets.png)

If you rename or delete a scene or source in OBS, its button on your wrist shows “Not found”. Remove the button from the layout preview and select the scene or source you want to use.

## Position and size {#place}

Grab the panel to put it where you like, at the size you like ([Grabbing and moving the panel](/start/basics#grab)). It stays there the next time you start OverRec.

### Back to wrist {#reset}

For when you lose it, or want its first place back. Either works.

- **"Back to wrist"** in "VR controls" → "Cannot find the wrist panel" in the PC settings window
- **"Back to wrist"** in ⚙ → "Position and size" on the panel

## The small sign {#mini}

When the panel is too big and in the way, make it small. The wrist then shows only what is easy to forget: recording, streaming, muted.

![The small sign, recording, with the mic muted](./img/panel-indicator.png)

- **Make it small**: press the inward diagonal-arrow button at the top right of the panel (pointed at, it says "Make small"). "VR controls" → "Make the wrist panel small" in the PC settings window does the same.
- **Bring the panel back**: point at the small sign, pull the trigger and let go.
- **Position and size**: the same place as the panel. It sits at the panel's bottom edge, centered: the panel rises out of it when it opens. Move or resize either one and the other follows.
- **Preview**: the camera button at its right end shows and hides what OBS shows ([The OBS preview](/preview#small)).

The small sign, too, is shown only while your wrist is turned toward your face.

## Which hand {#hand}

Choose **Left** or **Right** in ⚙ → "Worn on" on the panel. You point and press with the hand opposite the one the panel is on.

When you change hands, the panel appears at its first place on the new wrist.

## Haptic feedback {#haptics}

The controller vibrates when you point at a button, press it, or something is saved. When something goes wrong, it vibrates longer.

Turn it off from ⚙ on the panel or "VR controls" in the PC settings window.

## Controller bindings {#bindings}

You can bind the following OBS actions to controller buttons and use them without opening the panel.

- Save replay
- Start / stop recording
- [Pause / resume recording](/panel#pause) (`pause`)
- Mute the mic
- Screenshot
- Chapter
- Next scene

Games use the buttons, so **nothing is bound at first**. Bind only what you want to buttons that are free.

1. Start SteamVR.
2. Press **"Open bindings"** in "VR controls" → "Controller bindings" in the PC settings window.
3. In SteamVR's window, choose a button and bind an action to it.

The buttons that press and grab the panel can be changed in the same window.

:::tip
Stopping a recording from a bound button stops it at once, without asking. Bind it to a button you won't press by accident.
:::

## Display language {#language}

Choose it in "General" → "Display language" in the PC settings window. The settings window, the wrist panel and the tray menu use that language.
