# Omarchy idle inhibition: a gap between media and the idle service

## The observed behavior

During a controlled test on Omarchy 4.5.0-3, Firefox played a short local video and sent D-Bus desktop-portal inhibition requests with reasons indicating audio and video playback. The portal forwarded those requests, but the installed Omarchy Quickshell idle service had no D-Bus `org.freedesktop.ScreenSaver` handler. Hyprland reported no active idle inhibitor. In that tested configuration, Firefox playback did not inhibit the screensaver or automatic lock.

This is a version- and implementation-specific observation, not a claim that Firefox or idle inhibition is broken on every Linux desktop. The test was shorter than the inactivity timeout; it observed the inhibit request and idle state rather than waiting for a lock timeout to expire.

## Other activity signals are separate

Keyboard and mouse input reset the native idle monitor. Strawberry can report playback state through MPRIS, while image-generation and chat applications have request or task lifecycle signals. Finding those signals does not mean the desktop idle service consumes them. In the tested setup, no bridge connected Strawberry, image generation, chat or coding-agent activity to Omarchy's idle service.

An application merely being open is not a reliable activity signal: it can stay open long after work or playback has ended. Activity-aware inhibition needs a signal tied to playback or active work, and the corresponding desktop service must actually recognize that signal.

## Status and references

The issue remained unresolved in the tested Omarchy release. The investigation found no simple existing configuration switch that connected the D-Bus media requests and application task signals to the Quickshell idle monitor. No replacement daemon or custom bridge was installed as part of the investigation.

See the related [Omarchy issue #6475](https://github.com/omacom/omarchy/issues/6475) and [implementation proposal #13359](https://github.com/omacom/omarchy/pull/13359). Check current upstream behavior before applying this finding to another Omarchy release.
