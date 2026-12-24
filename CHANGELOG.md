# Changelog

## 1.2.2 (2026-12-24)

- 7PhysX: Detect Shape now recognizes curly locks (G, S and spiral shapes) and adds 3 fixed pins at the base plus more sway pins on the curls.
- 7PhysX: on a curly lock, each part follows only its own turn and no longer pulls other parts of the art.
- 7PhysX: Mesh Reach now adjusts to the thickness of the lock by itself.
- 7PhysX: a loose piece of art with no pin stays still instead of being crumpled.
- 7PhysX: two separate locks on the same layer no longer pull each other.
- The other plug-ins did not change.

## 1.2.1 (2026-12-22)

- Security fix: the installer no longer runs a Nexus installer found in the same folder. To get Nexus, open its own installer.
- The installer only uses files that belong to Windows, never the ones in the folder it is in.
- Clean install now says that it also deletes the license on this PC.
- If the new installer does not open, the message says what to do.
- The effects themselves did not change.

## 1.2.0 (2026-12-22)

- New, simpler installer. In Repair, you choose which plug-ins stay and which go.
- Updates are now automatic, also if you already had the plug-ins: they download and install when you close After Effects. You can turn this off in About.
- About now shows our other apps.
- 7Liquid now shows the package version, 1.2.0. It used to say 1.4.0. It is the same plug-in, with nothing removed.
- The effects themselves did not change.

## 1.1.0 (2026-12-21)

- The installer asks Portuguese or English first, and the plug-ins open in that language.
- New license, About and installer windows, easier to read.
- A Check for updates button in About, and a notice with what changed.
- Updates ask first. If you want them automatic, turn it on in the activation window.
- Updates show their progress and install when you close After Effects.
- Installer with Repair, Clean install and Uninstall.
- Updates now have their signature checked.
- Installer and activation fixes. The effects themselves did not change.
- Closing the installer in the middle of a copy no longer leaves it half done.
- Pasting a key that belongs to another of our plug-ins now says so.
- Choosing a folder by hand no longer drops the other After Effects folders found.
- After a reinstall, the plug-ins show up in Windows' Installed apps again.
- 7Flux now shows the package version, 1.1.0. It used to say v2.0. It is the same plug-in, with nothing removed.

## 1.0.3 (2026-12-21)

- Automatic updates, on from the start. A new version downloads while you work and installs after you close After Effects.
- You click once and Windows asks once. It never interrupts a render.
- You can turn off "Update automatically" to be asked first.
- One blue across the windows and the setup, and a new icon.

## 1.0.2 (2026-12-21)

- If GitHub is down, the plug-ins and the setup look for updates on a mirror.

## 1.0.1 (2026-12-21)

- A small window inside After Effects tells you when a new version is out. You can update, wait or skip it.

## 1.0.0 (2026-12-21)

- First release on GitHub, for After Effects on Windows.
- One setup with all 5 plug-ins: 7PhysX, 7Poly, 7Lume, 7Flux and 7Liquid.
- Before installing, it checks for a newer version and offers it to you.
