---
source_url: "https://github.com/InukaAsith/TwinDesk"
title: "GitHub - InukaAsith/TwinDesk: All your computers and your phone/iPhone, worki..."
account: "GitHub"
saved_at: "2026-12-10 23:34:41"
sync_id: "art_175f992cf7894ae682d07d079d68809a"
parse_status: "ok"
---

# GitHub - InukaAsith/TwinDesk: All your computers and your phone/iPhone, worki...

All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web a...

GitHub - InukaAsith/TwinDesk: All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed. · GitHub Skip to content Navigation Menu

ProductsPlatformGitHubRepository hosting, code review, and collaboration

CopilotAI coding agent for tasks, projects, and automated work

Build & ShipActionsCI/CD and automation

Code QualityQuality analysis, fixes, and enforcement

CodespacesCloud development environments

SecureCode SecurityVulnerability detection and remediation

Secret ProtectionSecret scanning and leak prevention

DevelopersLearnDocumentation

Certifications

BuildBuild with Copilot

Customize Copilot

Integrations

ExploreTrending repos

GitHub Sponsors

Developer articles

ChangelogChangelogYour source for the latest features, improvements, and fixes across GitHub products, all in one place.

BusinessesBy StageEnterprises

Small and medium teams

By IndustryHealthcare

Financial services

Manufacturing

See all industries

Evaluate GitHubWhy GitHub

Customer Stories

Business insights

Trust Center

Add-onsGitHub Advanced SecurityEnterprise-grade code security

Copilot for businessEnterprise-grade AI features

Premium SupportEnterprise-grade 24/7 support

ResourcesLearn & ConnectDocumentation

Resource center

Events & webinars

Community Forum

SupportCustomer support

GitHub Status

CompanyAbout

GitHub UniverseGitHub UniverseThe event for developers, by developers — talks, workshops, and what’s next for GitHub.

Repository navigation

Issues54 (54)

Pull requests7 (7)

Discussions

Security and quality

TwinDeskPublicSponsor

NotificationsYou must be signed in to change notification settings

Fork525 (525)

Star6.1k (6.1k)You must be signed in to star a repository

All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.

Contributing

Security policy

Latest commit

Folders and files

Repository files navigation

GPL-3.0 license

Your Mac, PC, Linux box, Android phone and iPhone, working as one desk. One mouse and keyboard for every computer. Screens, files, clipboard, notifications, cameras, calls and texts, shared. Free and open source. No account, no cloud, and on iPhone not even an app to install. An open-source alternative to Microsoft Phone Link, KDE Connect, Intel Unison and Synergy, in one app.

Intel Macs, Windows on ARM, .deb, Arch, NixOS and everything else: all downloads · iPhone without an app: TwinDesk Web

What's new in 3.2 · iPhone and iPad · Computers · Android · AirPlay · Every app · How it compares · Get started · User guide · Changelog · Website

What is TwinDesk?

You probably own more than one computer. A work laptop and a gaming PC. A MacBook and the Windows machine you can't give up. A Linux box under the desk. And a phone that's never more than a metre away. Each one is great on its own. Together they're a mess: two keyboards, files emailed to yourself, a phone you keep picking up, the same tab opened three times.

TwinDesk turns all of them into one desk.

Push the mouse off the edge of your Mac's screen and it carries on onto the PC, keyboard and all. Copy on one, paste on the other. Drag a file across the edge and drop it there. Open the PC's apps in windows on your Mac. Turn a tablet into a second screen. Answer your phone's calls from the computer, use its camera in your video calls, and drive the computer from the couch with it. Walk to another device and ReZume brings the tab, the video or the document you were on with you.

It's one app on every computer, so a Mac and a PC pair exactly like two Macs. Phones are full peers, not notification mirrors. And an iPhone, an iPad or any device with a browser joins by typing twindesk.local.

Looking for a Phone Link alternative? TwinDesk does what Microsoft Phone Link does (texts, calls, notifications, photos and your phone's screen and apps on the computer), and it also works on a Mac and on Linux, with an iPhone as well as Android, and without a Microsoft account. It replaces KDE Connect and Intel Unison the same way. See how it compares.

🔀 Any combination Mac, Windows, Linux, Android, iPhone, iPad and any browser, two at a time or all at once.

📡 Anywhere Same Wi-Fi, a USB cable, Tailscale, or no shared network at all: Bluetooth and a direct Wi-Fi link.

🔒 Yours alone No account, no cloud, no telemetry. Devices talk only to each other, end-to-end encrypted.

⚡ Built for speed A native Rust input lane over UDP, a parallel file engine, hardware video. How.

⬇️ Download

🍎 macOS13 Ventura or later

🪟 Windows10 and 11

Portable runs without installing (ARM64). Professional (free): x64 · ARM64

🐧 LinuxX11 and Wayland, x86_64 and ARM

ARM: .deb, AppImageNixOS: nix run github:InukaAsith/TwinDesk (more)Professional (free): .deb · AppImage

🤖 Android10 or later, phones, tablets and TVs

The full app adds notifications, texts and Accessibility; the computer can install it for you

📱 iPhone and iPadiOS 16 or later

🍺 Homebrew on macOS:brew install --cask inukaasith/twindesk/twindesk Update with brew upgrade --cask twindesk: TwinDesk opens again by itself if it was running, so a Mac you drive only through it gets its mouse back. The tap follows every release.

🐧 APT on Debian, Ubuntu, Mint and Pop!_OS, kept up to date by apt upgrade:

sudo install -d -m 0755 /etc/apt/keyrings curl -fsSL https://inukaasith.github.io/twindesk-apt/twindesk.gpg | sudo tee /etc/apt/keyrings/twindesk.gpg > /dev/null echo "deb [signed-by=/etc/apt/keyrings/twindesk.gpg] https://inukaasith.github.io/twindesk-apt stable main" | sudo tee /etc/apt/sources.list.d/twindesk.list sudo apt update && sudo apt install twindesk The repository follows every release within a few hours.

Already installed? Install now in the app updates it in place, with your edition's file (Portable stays Portable, Professional stays Professional). Update every device you pair: a newer TwinDesk still talks to an older one, and a new feature switches on when both sides have it. Every file and older version is on the releases page.

TwinDesk is free and has no paid Apple Developer ID or Windows code-signing certificate, so macOS and Windows don't know who made it and ask once before opening it. The source is all here.

The easiest way is Homebrew, which installs it ready to open: brew install --cask inukaasith/twindesk/twindesk

From the .dmg instead:

Drag TwinDesk into Applications and open it. macOS says it can't verify TwinDesk: click Done (not Move to Bin).

Open System Settings › Privacy & Security, scroll down to Security and click Open Anyway next to "TwinDesk was blocked". Enter your password, then click Open Anyway again.

You do this once; updates open normally. If macOS says TwinDesk is damaged and can't be opened, it isn't: run this in Terminal, then open it again:

xattr -dr com.apple.quarantine /Applications/TwinDesk.app 🪟 Windows

If the browser warns that the file isn't commonly downloaded, choose Keep (in Edge: ⋯ › Keep › Show more › Keep anyway).

When the installer shows Windows protected your PC (SmartScreen), click More info, then Run anyway.

On Windows 11 with Smart App Control on, unsigned apps are blocked with no Run anyway button. The only way past it is turning it off (Windows Security › App & browser control › Smart App Control settings), and on many Windows 11 versions it can't be turned back on without reinstalling Windows.

Open the downloaded .apk. Android asks to allow your browser or Files app to install unknown apps: tap Settings, turn on Allow from this source, go back and tap Install.

If Play Protect warns about an unrecognised developer, tap More details › Install anyway.

The full app (notifications, texts and Accessibility) is easiest installed by the computer over wireless debugging (Phone page › Notifications from the phone): Android then lets you turn those on. Installed by hand, Play Protect may block it, and Android 13 and later grey out notification access and Accessibility as a restricted setting: open Settings › Apps › TwinDesk, tap ⋮ › Allow restricted settings, then turn them on.

📱 iPhone and iPad

The IPA is unsigned: AltStore, SideStore or another signing tool signs it with your own Apple ID (how). The first time, iOS may ask you to trust your Apple ID as a developer in Settings › General › VPN & Device Management. TwinDesk Web needs none of this.

✨ New in 3.3

Multi-device, reimagined. Every screen goes where you drag it, a shortcut jumps the pointer to any monitor, a manager computer looks after the others, and your phone unlocks them.

🖥 Share screen map This computer's screens on one side, every device's own monitors on the other. Drag a screen onto the monitor it should fill, or add up to ten virtual displays and send each somewhere else.

⌨️ Jump to a monitor Give any device a shortcut of 2 to 4 keys. Pressing it puts the pointer straight on that screen, even while you're driving another computer.

🛡 Mesh managers One computer locks, sleeps, restarts or shuts down the others, each only after it accepts on its own screen. The phone can do it too, behind your fingerprint.

🔓 Unlock with your phone Fingerprint, Face ID or Touch ID unlocks a TwinDesk Pro computer's lock and login screens. A Mac with Touch ID or a PC with Windows Hello can unlock other computers too.

🗂 File Shelf A place for files on their way somewhere: drop or paste them in, drag them out, or shake a file while dragging it and a shelf opens under the pointer.

🎛 A better Deck Ready-made Media, Development, Gaming and Streaming pages, a look you set yourself, and a desk dashboard with coding agents, build status and a volume mixer.

📤 More ways to share Send with TwinDesk from Finder, Explorer or any file manager, the phone's internet for this computer, an iPhone over USB, and TwinDesk TV on Android TV.

🎮 Controller sharing Share this computer's controllers with other computers, several at once. Games there see an Xbox 360 or DualShock 4 controller.

🖼 Photo backup Pick the phone's albums and they're copied into a folder on the computer, new photos following whenever the phone connects.

Also new: Activity on every device, every feature per device in Multi-device (sound, camera, clipboard, notifications and files with each device at once), Who shares what across the mesh, a laptop's battery on every Overview, Linux on ARM, and Android Settings in sections. Everything, with credits, is in the changelog. 3.2 brought the Deck, TwinDesk Drive and the monitor map.

📱 Now on iPhone, iPad and any browser

🌐 TwinDesk Web Type twindesk.local in Safari, pair once, done. Screens, files, clipboard, notifications and a remote, with nothing to install.

📱 iPhone and iPad app Every page of the Android app, native on iOS, with Liquid Glass. Pairs over Wi-Fi, USB or Bluetooth. Add it to AltStore or SideStore.

🤝 Phone to phone Android to Android, iPhone to iPhone, Android to iPhone: clipboard, files, photos, notifications and screens between phones.

🪟 Glass look A new default style on every computer, with your accent's glow behind the window.

📺 AirPlay on Windows and Linux Mirror an iPhone, iPad or Mac to a PC, with sound.

🌍 Five languages, every app English, 简体中文, Русский, Türkçe and Português (Brasil), on computers, phones and the web.

Also new: Tailscale when devices aren't on the same network, mouse and keyboard over Bluetooth for a steadier pointer on slow Wi-Fi, the phone keyboard as a real USB keyboard, pens (an Apple Pencil, a stylus or a drawing tablet) with pressure and tilt in screen viewers, 4K screens, idle links that let laptops and phones sleep, and a round of security hardening. The full list is in the 3.0.0 release notes.

📱 iPhone and iPad: two ways in

🌐 TwinDesk Web: no app needed

Every TwinDesk computer can serve the iPhone app's little sibling straight to a browser. It works on an iPhone, an iPad, a Chromebook, a friend's laptop, anything with a modern browser.

On the computer, open TwinDesk › TwinDesk Web and switch it on. A pairing code and a QR code appear. (Mac, Windows and Linux, in one-to-one and Multi-device mode.)

On the iPhone, on the same Wi-Fi, open Safari and type twindesk.local. Or just point the Camera at the QR code.

Enter the code once. That's the pairing. The computer shows the browser in its sidebar as one more device.

Optional, recommended: Share › Add to Home Screen. TwinDesk then opens like an app, connects by itself, and the computer's notifications arrive as real alerts through Web Push, sent by your own computer with no server in between.

What you get in the browser:

Receive screen: the computer's screen, mirrored or as an extra display, with touch, a touchpad mode, keyboard, sound and the Apple Pencil as a pen on an iPad.

Files both ways, and Drop: a chat-like place for notes, links and photos.

Clipboard both ways, the computer's notifications, Ring, Lock and Sleep.

Remote: trackpad and keyboard, a gamepad (or a real one on the computer), the phone's camera and microphone on the computer.

Send screen through the computer's AirPlay receiver, and Shortcuts actions.

Several computers on the network? The pairing page lists them all to pick from.

📱 The TwinDesk app for iPhone and iPad

A native SwiftUI app with every page of the Android app. On the computer, an iPhone is a phone like any other.

The computer's screen on the iPhone or iPad, mirrored or as a second display, with touch, a touchpad mode and the Apple Pencil as a pen, pressure, tilt and eraser included.

Share Screen: the whole iPhone screen in a window on the computer, every app, like presenting in a video call.

Files both ways, Send to Computer in the share sheet, and the computer's folder in Files.

Photos on the computer: its Photos page shows the iPhone's photos and videos, newest first.

Clipboard both ways, the computer's notifications, its sound on the iPhone, the iPhone's camera and microphone on the computer.

Remote (touchpad and keyboard, gamepad, voice typing) and Media with the computer's Now Playing on the Lock Screen.

Wi-Fi, USB cable or Bluetooth. Off screen the session moves onto Bluetooth, and back to Wi-Fi when you open TwinDesk.

Shortcuts and Back Tap: send the clipboard, send files, show the computer's screen, lock it, play or pause.

iPhone gets a tab bar (Liquid Glass on iOS 26), iPad gets a sidebar with two columns, drag and drop and keyboard shortcuts.

TwinDesk isn't on the App Store yet (that's what sponsoring pays for), so you install the IPA with your own Apple ID:

Install AltStore or SideStore on the iPhone.

Tap Add to AltStore (or SideStore) above on the iPhone, or add this source by hand: https://raw.githubusercontent.com/InukaAsith/TwinDesk/main/altstore.json

Install TwinDesk from the source. It updates from there when a new version is out.

With a free Apple ID, apps installed this way have to be refreshed every 7 days; AltStore and SideStore do it for you in the background. Needs iOS or iPadOS 16 or later.

Or let the computer do it (new in 3.2, opt in): the TwinDesk iPhone page on Mac, Windows or Linux signs the app with your own free Apple ID, installs it over the cable or Wi-Fi and refreshes it before it expires. Updates install the same way.

💻 Computer to computer

A Mac and a Windows PC. Two Macs. A gaming PC and a Linux laptop. Pair any two computers and they behave like one: one mouse and keyboard, one clipboard, files that go where you drag them, and each other's screens, apps, cameras and speakers whenever you want them. Every feature has its own page and its own switch, and nothing runs until you turn it on.

🖱 One mouse and keyboard

Push the pointer off the edge of your screen and keep working on the other computer, as if they were one. Your keyboard follows the pointer, and so do Caps Lock, Num Lock, media keys, volume and brightness. Trackpad gestures (Spaces swipes, pinch to zoom, show desktop) carry over. Each computer's own trackpad takes its pointer back, shake the mouse to find the pointer, and a double-tap of the hotkey brings everything home.

Where the other computer is: drag the screens on the Mouse page to match your desk.

Cursor lock keeps the pointer on the computer it's on: Scroll Lock (F14 on a Mac), the Mouse page, or the tray and menu bar.

Hold a key to cross (new in 3.2): pick Command, Control, Alt or Shift and the pointer leaves the screen only while it's held, so it never slips over by accident.

Emergency return (new in 3.2): Control+Alt+Command+Esc (or your own shortcut) stops sharing at once and brings the mouse and keyboard home.

Linux touchpads drive the other device with taps, two-finger scrolling and pinch.

Over Bluetooth on busy Wi-Fi (off by default): the pointer and keys ride Bluetooth while screens, files and the clipboard stay on Wi-Fi.

🪟 Move windows

Hold Right Ctrl (Right Command on a Mac), grab a window and drag it past the edge of the screen. It moves to the other computer and keeps working there. Let go of it on the way back and it returns to where you grabbed it.

🧩 The other computer's apps, in windows of their own

Open a Windows app on your Mac (or a Mac app on your PC) and it gets a window of its own, with its own Dock icon or Start-menu pin. No full remote desktop, just the app you need, next to your own.

🖥 Extended display and remote screen

Extend your Mac onto a PC or another Mac with a real virtual display, or mirror it. Or bring the other computer's screen into a window and control it from there.

Low-latency H.264 or H.265, hardware encoding with a fallback, up to 4K.

Fastest, Smooth or Steady playback, a frame-rate cap, and optional frame generation.

Pens (new in 3.0): a stylus, a drawing tablet or an Apple Pencil over Sidecar draws on the other computer with pressure, tilt and eraser. Real multitouch on Windows.

Any size on Windows (new in 3.2): Extend with a custom width and height, 320 to 7680.

Linux: Extend on GNOME and X11, and a guide for KDE Plasma on Wayland.

📁 Files, shared folders and terminal

Drag files across the screen edge and drop them anywhere, or copy with ⌃⌥C and paste with ⌃⌥V (Ctrl+Alt+C/V on Windows and Linux), into a folder or straight into the app in front. Send from the macOS Share menu or Explorer's Send to, or share a folder that shows up as a network drive on the other side. Big and small, files move on fx2. Need a shell? ssh twindesk opens one on the other computer, no passwords needed.

TwinDesk Drive (new in 3.2, in File Sharing) keeps one folder the same on all your computers, with no cloud. Each keeps its own copy and works offline; they swap what changed when they connect. A file changed on two at once keeps both, and deleted files go to the Trash or Recycle Bin. How it works.

📋 Shared clipboard

Copy on one computer and paste on the other, instantly or when you switch over. Pictures go too, up to 10 MB: take a screenshot with Win+Shift+S on the PC and paste it on the Mac. Entries from password managers are skipped, and a Recent list keeps the last few things you copied. History can also be kept across restarts, encrypted, for a day up to a year.

📷 Camera sharing

Show the other computer's camera in a window, or send it to a webcam every app can pick: TwinDesk Camera in Zoom, Teams, Meet or the browser. A computer shares its camera only when you allow it, and a popup there says who is watching. The same works with a phone's camera.

🔊 Sound, microphone, notifications and Wake-on-LAN

Hear one computer's sound on the other, and use one computer's microphone on the other, each way on its own switch. See one computer's notifications on the other as native notifications. Wake a sleeping computer with Wake-on-LAN.

🧭 Every page on a computer

Every page but General, About, Connection and Overview can be switched off in General › Modules, and search (⌘K, Ctrl+K) finds any setting by what it does.

🕸 TwinDesk Mesh: every device at once

Your laptop, your desktop, the Linux box in the corner and your phone, all connected at once, each talking straight to the others with no hub in between.

One mouse, every screen. Line your devices up on the map once, and the pointer goes from the PC to the Mac to the Linux laptop to the phone.

One clipboard. Copy on any of them, paste on any other. The newest copy wins.

One notification pool. Your phone buzzes, and every computer shows it.

One map for every monitor (new in 3.2): drag every device's monitors into place, and the pointer crosses only where they touch, even through an offline device to the next one.

Pair once, join all. A new device paired with one computer meets the rest by itself.

Every screen, anywhere (new in 3.3): drag any of this computer's screens onto any device's monitor, one screen to several devices or two to one monitor, with up to ten virtual displays.

Jump with a shortcut (new in 3.3): 2 to 4 keys put the pointer straight on any device.

Every feature, per device (new in 3.3): sound, microphone, camera, clipboard, notifications and files with each device at once, by each pair's own choices, and Who shares what across the mesh.

Mesh managers (new in 3.3): one computer, or your phone, locks, sleeps, restarts or shuts down the others, each only once it has accepted on its own screen.

Pages follow the device (new in 3.3): pick a TV or a browser, and the pages it can't use stay one click away under the computer that can.

Turn it on in the Multi-device page, and off again any time with everything as you left it. Connecting just two devices? Keep it off: the one-to-one mode does the same with less. The one-to-one app's pages are here too: files (the fast way, over HTTPS), the Camera, the Remote, the Deck, TwinDesk iPhone, Modules, TwinDesk Drive and pictures on the clipboard. ReZume works with one device at a time, picked on its page (picking a computer picks this one there too). The mouse and keyboard over Bluetooth work between Macs and Windows PCs. Not yet: files dragged to more than one device at a time. The phone connects to one computer at a time, and Linux joins over the same Wi-Fi only. Mesh uses the tdv2 lane in Node. See docs/mesh.md.

🔐 Editions: Standard, Professional and Portable (Windows, Linux)

Every edition is free and open source (GPL-3.0): no account and nothing to pay. Install one over another any time and your pairings and settings stay. About › Editions in the app shows which one you have.

TwinDesk (Standard) is the normal download: everything between your computers and phones.

TwinDesk Professional (free) adds a system service that lets TwinDesk's mouse and keyboard reach what an app can't: UAC prompts, the lock screen, Ctrl+Alt+Del, windows run as administrator, polkit, and the login screen after a restart or sign-out (the Login & UAC page, Login & admin on Linux). It also has Biometric unlock (a phone's fingerprint or Face ID, Touch ID or Windows Hello unlocks and signs in; on Windows as the default sign-in option or picked from Sign-in options) and mesh managers. The Standard edition shows these pages but has none of it inside. Its files are the FullKVM ones. Details.

TwinDesk Portable (Windows) is one .exe that runs without installing. As administrator it also does the firewall, folder sharing and Wake on LAN; drivers, Login & UAC and the calls' sound need the installed app.

All are on every release, and the updater keeps each on its own edition.

📺 AirPlay receiver: mirror an iPhone to any computer

AirPlay used to stop at Apple TVs and Macs. With TwinDesk 3.0, a Windows PC and a Linux box are AirPlay receivers too. Open Control Center on an iPhone or iPad, tap Screen Mirroring, and your PC is in the list, right next to the Apple TV. Pick it, and the whole iPhone screen appears on the computer, with its sound. A Mac mirrors to it the same way.

No app on the iPhone. It's the AirPlay already built into iOS, iPadOS and macOS.

Screen and sound, for presenting, demos, a game on the big screen, or a video from any app.

Video or music only: tap AirPlay in Photos, Safari, Music or YouTube and pick the computer.

On a Mac, macOS has its own AirPlay Receiver; the page shows where to switch it on and the three taps on the iPhone.

Pairs with everything else: with the iPhone app or TwinDesk Web, mirroring is how the iPhone shares its screen; the TwinDesk app can also do it with Share Screen.

Plus SMB for the Files app. The same page shares a folder on the computer that an iPhone or iPad adds in Files › ⋯ › Connect to Server, so the computer's files sit right next to iCloud Drive.

🤖 Android: a full peer

Most phone links stop at notifications and a file drop. In TwinDesk your Android phone or tablet is a full peer: it pairs like a computer and gets the same features, plus its calls, texts, photos, files, apps and camera. On the computer, the phone's Overview is one tap from everything: customizable Shortcuts (show its screen, send files, notifications, apps), Quick actions (Wi-Fi, Bluetooth, Do not disturb, torch, ring mode and volume), its battery, signal, network and storage, the latest clipboard and its most-used apps.

📞 Calls and messages

Answer, decline and make your phone's calls from the computer. When it rings, a small window shows who's calling with Answer and Decline. With Bluetooth, the computer becomes the phone's headset, so you talk and listen right there. Read and reply to your texts, WhatsApp, Instagram and Telegram on Messages, pictures included, with the people's pictures, search, Delete and a choice of which chat apps show. A call can pause what plays on the computer and play it again when it ends (Calls › Sound).

📲 Phone apps in windows

Open single Android apps in windows of their own, side by side with your desktop apps. Pin them to the Dock or the Start menu and use them like any other app, with your mouse and real keyboard. Mirroring shows the whole phone in a window instead, with touch, mouse, keyboard and its sound. Install .apk files on the phone straight from the computer.

🖼 Photos, phone files and Mount

Browse the phone's photos and videos by album, open any of them big (or in another app with Open with…), save or remove one or many. Phone Files browses the phone's whole storage: save, upload, rename, delete, or just drop files on the page. Shared folders work both ways. On a Mac, Mount puts the phone in Finder like any drive.

📷 Phone camera and microphone

The phone's back or front camera in a window on the computer or as the TwinDesk Camera webcam in any video call, mirrored if you like, from 720p to 4K, with its light, zoom and a snapshot, and the phone as a microphone for the computer.

🖱 Your mouse and keyboard on the phone

Push the pointer past the screen edge and it carries on onto the phone. Type in any Android app with your real keyboard. New in 3.0: the phone keyboard as a real USB keyboard, so every symbol and accent in the phone's own layout comes out right.

🎮 Remote, Deck and gamepad

Touchpad and keyboard for the couch, with the keys a phone keyboard lacks. A three-finger tap is a middle click.

Air mouse and Presentation (new in 3.2): point the phone to move the pointer, or run slides with a laser pointer. Android, iPhone and Web.

Gamepad, laid out like an Xbox controller. Its buttons press the keys you choose, or turn on Real gamepad and the computer sees an actual controller (Windows and Linux).

A Bluetooth gamepad for any computer, the Mac included, with no TwinDesk and no driver there.

🎛 Deck (new in 3.2, on Android, iPhone and Web): a grid of buttons for the computer, in spaces and pages. Shortcuts, live sliders for sound and brightness, Bluetooth devices, the sound output, files and saved scripts opened like a double-click, and a full-screen mode with widgets. Its window space shows the computer's windows: tap apps, pick a layout and they're arranged, or save a set and arrange it again with one tap.

🖥 Tablet as a second screen

Turn a tablet or phone into an extra monitor. Extend for more desktop space, or Mirror to show what's on your screen. Use touch as the mouse, or switch on touchpad mode.

📤 Files, clipboard, notifications, media and sound

Files. Send to computer or Copy to computer from any Android app's share menu; from the computer, the Share menu, Send to, a drag across the screen edge or ⌃⌥C / Ctrl+Alt+C.

Clipboard. Text and pictures both ways, the phone's screenshots included.

Notifications. The phone's on the computer as native notifications, or in TwinDesk's own pop-ups with Reply, buttons, pictures and live progress; per app Show, No pop-ups or Hide, paused on a schedule, one-time codes copied by themselves; and the other way around.

Media. What's playing on the phone, with play, pause, skip and seek on the computer, and the computer's Now Playing on the phone.

Sound. The phone's sound on the computer, or the computer's on the phone.

Which Mac display (new in 3.2): pick the monitor an Android phone mirrors, from the Screen page or the viewer's toolbar.

🧭 Every page for a phone

🤝 Phone to phone

Android to Android, iPhone to iPhone, Android to iPhone. Pair two phones like a computer, then share the clipboard, notifications, files both ways, photos, messages and screens. Either phone can host, and a phone-to-phone session takes the computer's place while it lasts.

🔁 ReZume: pick up right where you left off

You were reading something on the PC. You sit down at the Mac. A button is already waiting in the Dock: Continue. Click it and the same page is open, the video is at the same second, the document is ready to edit.

Web pages, read straight from the browser's address bar, opened in your default browser.

Videos at the same moment: YouTube, Vimeo, Twitch, Dailymotion or a video file.

Documents three ways: a Preview copy, Edit the original live (save on the Mac, it's saved on the PC), or the app's own Window streamed across.

Phone ↔ computer: the phone's tab or app on the computer, and Open on computer in the share sheet.

Off until you turn it on, and a document's path never leaves the device.

Off until you turn it on, one switch for the pair. Until then nothing is read and nothing is asked.

A document's path never leaves the device. Only its name and size do, and the file goes only to the side that asked for it.

Edit shares only that one file (and the lock and temporary files the app makes beside it), over WebDAV inside TLS with the session's own certificate and a secret path. It's unmounted when the session ends.

Preview copies live in a cache folder that's emptied when TwinDesk quits.

Only http and https addresses are ever opened.

Allowlists: every app ReZume has met is listed with a switch, how often it was sent and when. New apps can start allowed or blocked.

The full design is in docs/rezume.md.

⚡ Fast by design: tdv2 and fx2

tdv2: every mouse move travels on its own encrypted UDP lane, in native Rust inside the helper. A lost packet never holds back the next one, a move never waits behind a file, and nothing is allocated per move, so no garbage collector ever pauses your pointer.

fx2: files move in a process of their own, in parallel ranges, hashed while they stream. 10,000 small files went from a PC to a Mac in under 48 seconds.

Quiet when idle: with nothing in use, links stop pinging every second so laptops and phones can sleep, and every engine starts only when it's needed.

Always compatible. Older TwinDesk, Bluetooth, or a firewall that blocks UDP? Everything falls back by itself. General › Advanced › Engines in use shows what this session runs on.

Why. Until 2.5 every mouse move rode the same TLS-over-TCP stream as everything else. On Wi-Fi, one lost packet holds back every byte behind it until it's resent (head-of-line blocking), so the pointer stuttered for 20–300 ms whenever the air got busy or a file was on its way. On top of that, each move was turned into JSON in the helper, parsed by Node, and garbage-collected.

The lane. When both sides have 2.5, the session negotiates a UDP lane next to it (il: {v: 1} in hello and welcome). Each move is one small authenticated packet:

'T''L' | ver | type | seq u64 | AES-256-GCM(body) | 16-byte tag MOVE: route, move number, last event number, running total x, y Exact under loss. Each MOVE carries the running total, not a delta, so a lost packet costs nothing: the next one puts the pointer exactly where it belongs. The last move is sent again at +8 ms and +24 ms so the pointer always lands where you stopped.

Clicks never overtake moves. Clicks and keys are numbered, fenced to the moves before them and sent on both the lane and the reliable session; the receiver applies them in order, exactly once.

Secure. Per-session keys from HKDF-SHA256, AES-256-GCM, a 64-packet replay window as in WireGuard. Anything that doesn't authenticate is dropped.

Follows you. The peer's address is the last authenticated packet's, so the lane follows a switch between Wi-Fi and cable.

Prioritised. Voice-class DSCP marking (a qWAVE flow on Windows), and Windows' Wi-Fi low-latency mode while you drive.

Native. native/tdfast (Rust, C ABI) is linked into the Swift helper on the Mac, the C helper on Linux and loaded by the C# helper on Windows. Moves go from the input hook to the socket and from the socket into the OS's input without touching JavaScript. The helpers, Node's fallback lane, Multi-device and the Android app allocate nothing per move, and the Windows helper runs with the sustained-low-latency GC mode.

Fallback. No lane (an older app, Bluetooth, UDP blocked) means input stays on the session exactly as before. General › Advanced › Input protocol lets you pick UDP (tdv2), the default, or TCP (tdv1). The old and new protocols side by side: docs/protocol.md.

Its own process. A "TwinDesk Files" utility process runs its own HTTPS server, so reading, hashing and writing never block the window, the clipboard or input.

Parallel ranges. A large file is fetched as several byte ranges at once.

Verified while streaming. Every range is hashed on the way and the hashes travel with file.end, so a received file is checked without being read again.

Small files fast. Up to 16 files in flight, asynchronous writes with backpressure on every receiver, and no O(n²) queue scans.

Hardened. A file stops at the size it was offered with, a full disk fails cleanly, and a sender can't choose the name of a temporary file.

Negotiated as fx2 in hello and welcome. An early failure falls back to the previous HTTPS path, then to chunks on the session. Bluetooth, Wi-Fi Direct and older apps keep working.

📡 Connections

You never have to choose. TwinDesk uses the same network when there is one, moves a phone onto the USB cable when you plug it in, and falls back to Bluetooth when the Wi-Fi goes: on a train, or in a café whose guest Wi-Fi blocks devices. When a screen or a big file needs more than Bluetooth, TwinDesk brings up a direct Wi-Fi link for as long as it's needed. Away from home, devices on the same Tailscale network find each other too.

Who can turn up over Bluetooth is up to you: Bluetooth with phones (on) and Bluetooth with computers (off until you want it), on the Connection page.

🧭 Every TwinDesk app

The same TwinDesk runs on Mac, Windows and Linux. The phone apps and TwinDesk Web connect to any of them. The iPhone and iPad app and TwinDesk Web came in 3.0.

✅ yes · ◐ partly · ✗ no · — doesn't apply

Most of the ✗ on iPhone and iPad come from iOS itself: an app there can't read other apps' notifications, handle calls or texts, or be driven by another device's mouse.

⚖️ How it compares

Most tools do one part of this: a shared mouse and keyboard, a phone link, a second screen or file sending. TwinDesk does all of them in one app, on every platform. These tables were made in November 2026. If something here is out of date or wrong, please open an issue and it will be fixed.

✅ yes · ◐ partly · ✗ no · — not confirmed

🚀 Get started

Download TwinDesk for each computer and your phone (above). On an iPhone you can skip this: use TwinDesk Web.

Open it on both. They find each other on the same network, over Bluetooth, or over a USB cable for a phone.

Pair once by comparing a code or scanning a QR code (on a USB cable, just click Allow). From then on they connect by themselves.

Turn on what you want. Every feature starts off and isn't even loaded until you switch it on.

The user guide has the steps for each OS, troubleshooting and the known limitations.

For an Android phone's screen, apps and camera in windows, TwinDesk walks you through turning on wireless debugging once (details). Files, clipboard, calls and photos work without it.

TwinDesk only talks to devices you've paired with, directly over your own network, Bluetooth, a direct Wi-Fi link or a cable. There are no accounts, no telemetry and no cloud relay. Your calls, texts, photos and camera go straight from the phone to your computer and nowhere else. Pairing locks out an address that keeps guessing wrong. The only internet request is an update check against GitHub's public releases, which you can turn off.

Code signing policy

Free code signing on Windows provided by SignPath.io, certificate by SignPath Foundation.

Only the Windows installers built from this repository by the Build Windows GitHub Actions workflow, on GitHub-hosted runners, are signed. Every signing request is approved by hand.

Committers and reviewers: @InukaAsith (outside contributors send pull requests, which he reviews before merging)

Approvers: @InukaAsith

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it (see Privacy above: the only automatic request is the update check against GitHub's releases, which can be turned off).

Everything below is for the curious and for people building TwinDesk themselves.

On Linux, TwinDesk runs on both X11 and Wayland. On Wayland, the mouse and keyboard go through evdev and uinput (the Setup screen grants access once), screens are captured through the desktop portal, and the clipboard goes through wl-clipboard. A few things work a little differently:

Input access on Wayland. Reading /dev/input means reading every key typed, so it goes to TwinDesk's helper alone: Setup's Fix installs a setgid input copy of the helper (the NixOS module a wrapper) and never adds your account to the input group. General › Input access › Remove undoes it. Details and the manual undo are in docs/nixos.md.

Shared folder. Sharing uses Samba. The first time, one password prompt installs it if it's missing and adds a network-only account. The other computer's folder is connected with GVFS and shows in the file manager's sidebar.

Copy and paste files. Ctrl+Alt+C copies what's selected in the file manager in front (or files you already copied), and Ctrl+Alt+V pastes into the file manager window in front (else Downloads). Right-click › Send to works in Nautilus, Nemo, Caja, Dolphin and Thunar.

Dragging files across the edge. Files dragged in from the other computer are dropped into the folder under the pointer, or the desktop. On Wayland, they go to the file manager window in front. Dragging files out of Linux needs an Xorg session.

Extend. On GNOME (Wayland) it uses Mutter's own virtual monitor; pick "Virtual remote monitor" when the desktop asks which screen to share. On X11 it switches on a spare output of the graphics driver (not available on NVIDIA's driver). That needs a small helper, which the .deb installs; with the AppImage, Share screen › TwinDesk virtual display › Install puts it in once, with your password.

Apps and ReZume windows. Opening this computer's apps on the other side needs an Xorg session.

Virtual camera and gamepad. TwinDesk Camera is a v4l2loopback device, and Real gamepad a uinput controller ("TwinDesk Gamepad"); each asks for your password once, the first time it's turned on.

Bluetooth and Wi-Fi Direct. Bluetooth LE goes through BlueZ, and direct Wi-Fi links through NetworkManager, hosted beside the computer's own Wi-Fi where the adapter allows (2.4 GHz groups for a phone).

The input lane. If firewalld blocks inbound UDP, the tdv2 lane never comes up and input stays on the session, as in 2.4.

Android phone. Everything in Android works on Linux too. The package carries adb; the Setup screen's firewall fix opens mDNS (5353/udp) so the phone's wireless debugging is found.

🤖 Android in detail

Install TwinDesk on the phone, open it next to TwinDesk on the computer and pair from Connect › Nearby, or scan the computer's QR code. The phone needs Android 10, and Android 11 for everything that goes through wireless debugging.

The phone app

Tabs at the bottom on a phone (Overview, Connect, Screen, Files, More), a sidebar on a tablet. Every page names the computer it's connected to:

And outside the app:

Share sheet: Send to computer, Copy to computer and Open on computer in every app's Share menu.

Quick Settings tiles: Send clipboard and Wireless debugging.

The ongoing notification shows what's connected, with Exit.

The computer can install the full app over wireless debugging (Phone page › Notifications from the phone): Play Protect blocks downloaded apps that read notifications or texts, or use Accessibility, so the download leaves those out and the computer adds them. Settings and pairing stay.

Wireless debugging

Files, the clipboard and notifications work right away. The phone's screen, its apps in windows, touch, your mouse and keyboard on the phone and its sound go through wireless debugging, which TwinDesk pairs with once:

Until it's paired, a card on Connect (on the computer and on the phone) walks you through it. Open Developer options › Wireless debugging › Pair device with pairing code on the phone and type the 6-digit code on the computer, or on the phone in TwinDesk's notification.

After that TwinDesk switches wireless debugging on by itself when it needs it, follows it to its new port every time it restarts, and keeps the pairing from expiring. Phones that switch it off on every Wi-Fi change or screen lock (MIUI, HyperOS) get it switched back on as soon as they're unlocked. Wireless debugging only runs while USB debugging is on too, so TwinDesk turns both on.

Xiaomi, Redmi and POCO also need Developer options › USB debugging (Security settings) for touch, mouse and keyboard. Without it the screen shows but input is refused.

Limited control works without wireless debugging, through TwinDesk's Accessibility in the full app.

On a Mac, the phone in Finder. Turn it on in the Mount page and click Mount: the phone shows under Locations like any server.

⚙️ How it works

Each computer runs an Electron app, which handles the window, pairing, the link and the state machines. Next to it runs a small native helper for everything the OS keeps to itself: capturing and injecting input, virtual displays, gestures, window capture and native drag and drop. Inside each helper, tdfast (Rust) runs the tdv2 input lane.

The link between two devices is one TLS session wherever it runs: on the local network, through a phone's USB cable (adb), or through Bluetooth LE (a GATT pipe of TwinDesk's own, shared/blepipe.js). When a session on Bluetooth needs bandwidth, shared/netlink.js brings up a Wi-Fi Direct group or joins a phone's hotspot, moves the session onto it, and takes it down again once nothing needs it.

Beside the session run the tdv2 UDP lane for input (shared/inputlane.js, native/tdfast), fx2 for files (shared/fx2-engine.js in its own utility process) and WebRTC for screens, cameras and sound. Each is negotiated in hello and welcome and falls back by itself.

Ports: TCP 47800 (the session and files), UDP 47801 (discovery), and the input lane and fx2 on ports the two sides agree on per session.

🪶 Electron, and why TwinDesk isn't a memory hog

"Electron app" often means "a browser tab that eats a gigabyte". TwinDesk uses Electron for what Chromium is genuinely best at, and keeps everything else out of it.

What Electron does here

The windows you click around in: the pages, the sidebar, settings. One codebase draws the same app on Mac, Windows and Linux, which is why a Mac and a PC pair exactly like two Macs.

Media. Chromium's WebRTC stack gives TwinDesk hardware H.264/H.265 encoding and decoding, low-latency screen streaming, cameras and sound on every OS, battle-tested by billions of video calls. Writing that natively three times would be slower to ship and less reliable.

The session logic (pairing, the link, state machines) in Node, shared with every platform.

What Electron doesn't do

Input never touches JavaScript. Mouse moves go from the OS's input hook to the network and back into the other OS through a small native helper (Swift on Mac, C# on Windows, C on Linux) and tdfast, a Rust core. Nothing is allocated per move, so no garbage collector can stall your pointer.

Files move in a separate utility process (fx2), started only when a transfer needs it.

Why it stays light

Nothing loads until you turn it on. Every feature is off on a new install, and a feature that's off isn't even required into memory.

Windows that aren't needed go away. Hidden helper windows (popups, viewers, the HUD) are closed after 30 seconds of not being needed, instead of keeping a renderer alive all day.

Event-driven, not polling. Idle links don't ping every second, and timers run only while something needs them. In the tray on a Mac, TwinDesk measured about 0.3% CPU for the app and 0% for its helper.

It starts fast: compiled code is cached on disk, and each window loads English plus its own language only.

What it costs. On a MacBook Air, with the window open and an Android phone connected, all of TwinDesk's processes together used 147 MB (resident memory, measured while writing this). Most of that is Chromium itself, the same engine your browser and chat apps already keep in memory, and it doesn't grow with how long TwinDesk runs.

Want to see what your session uses? General › Advanced › Engines in use lists the input lane, the file engine and the connection in use right now, and why a faster one isn't, if it isn't.

🛠 Build and run

You need Node.js 18+ on every platform, and Rust for the native input lane (without cargo the helpers build without it and Node's lane is used).

macOS (13 Ventura or later)

xcode-select --install # Swift compiler for the helper rustup target add aarch64-apple-darwin x86_64-apple-darwin cd mac npm install npm run build:helper npm start # run from source npm run dist && npm run dmg # build TwinDesk.app and TwinDesk-<version>-<arch>.dmg in mac/dist/ The disk image is named after the app inside it: TwinDesk-3.3.4-arm64.dmg for Apple Silicon, TwinDesk-3.3.4-x64.dmg for Intel. Keep arm64 and x64 in the names on a release: the in-app updater picks the one for each Mac by them. npm run dist:x64 && npm run dmg (or npm run dmg:intel) builds the Intel app from an Apple Silicon Mac, cross-compiling the helpers and tdfast.

On first launch, TwinDesk asks for Screen Recording, Accessibility and Input Monitoring (once; after that the General page shows each permission's status).

npm run dist signs the app with a certificate of its own, made the first time in ~/.twindesk-signing (keep a backup). macOS keeps permissions per signature, so with the same certificate they carry over when an update is dragged into Applications.

Windows 10 / 11

cd windows npm install npm run build:helper :: .NET Framework's csc.exe, and tdfast.dll with cargo npm start npm run dist :: NSIS installer in windows\dist\ npm run dist -- arm64 :: the Windows on ARM installer (or `x64 arm64` for both) For the arm64 lane, rustup target add aarch64-pc-windows-msvc. The installer adds the firewall rules (for every network profile, and one for the helper's input lane). The Setup screen, shown once, offers to fix the firewall if something changed and to install the optional Virtual Display Driver for Extend.

Linux (X11 or Wayland)

sudo apt install build-essential libx11-dev libxi-dev libxtst-dev libxext-dev libxrandr-dev libxfixes-dev cd linux npm install npm run build:helper npm start npm run dist # AppImage and .deb in linux/dist/ The Setup screen walks you through the rest. On Wayland that means input access (one admin prompt, then log out and back in once). Extend on GNOME Wayland uses Python 3 with GObject and GStreamer's PipeWire plugin (python3-gi, gstreamer1.0-pipewire), which GNOME desktops already have.

NixOS & Nix Flakes

TwinDesk includes a flake.nix with package, dev shell, and NixOS module support:

nix run github:InukaAsith/TwinDesk # run directly nix develop # development environment { programs.twindesk = { enable = true; user = "yourusername"; # adds to input/uinput groups for Wayland KVM }; } See docs/nixos.md for full options (firewall, Wi-Fi Direct capability wrappers, virtual displays, and more).

Testing the Linux app from a Mac

linux/scripts/vm-test.sh runs it in a Parallels Desktop Linux VM: it copies this checkout into the VM, builds the helper, starts TwinDesk in the VM's desktop session and drives it from the Mac.

linux/scripts/vm-test.sh start # sync, build and (re)start it in the VM linux/scripts/vm-test.sh shot linux.png # screenshot of its window linux/scripts/vm-test.sh log Android

cd android ./gradlew assembleRelease # JDK 17+; app/build/outputs/apk/{standard,full}/release/ standard is the build people download. full adds notification access, the SMS permissions (Messages) and the Accessibility service, which Play Protect blocks in downloaded apps; the computers install it over wireless debugging, so npm run dist on each platform bundles the newest android/dist/*-full.apk.

GitHub Actions

Build Android, Build Linux, Build Windows and Build AUR (Actions tab › Run workflow) make the standard and full APKs, the AppImage and .deb, the x64 and arm64 installers with the native lane, and the Arch package. Set the ANDROID_KEYSTORE secret to the key the Android app is signed with (base64 -i ~/.android/debug.keystore): the APKs then install over existing ones, and the Linux and Windows builds carry the full Android app.

Build Windows signs the installers through SignPath: set the SIGNPATH_API_TOKEN secret to the SignPath CI user's API token and pick the signing policy (test-signing, release-signing, or none for unsigned) when running the workflow. Alternatively, to Authenticode-sign with a certificate of your own, set WIN_CSC_LINK to a base64-encoded code-signing .pfx and WIN_CSC_KEY_PASSWORD to its password (run with signing none). When WIN_CSC_LINK is set, the build fails if signing can't complete instead of publishing an unsigned installer.

TwinDesk wouldn't be what it is without these people, who carried the biggest parts:

Sithara Punchihewa (@sitharapunchihewa): the idea of TwinDesk on every platform in the first place, and much of the testing and code since.

Erdoğan Yeşil (@erdodo): the mesh that Multi-device is built on (#29), and #8 and #9.

Ricardo Ortega Magaña (@icariantk): Multi-device rebuilt per device, every feature with every device at once, Monitor 2 per device, Who shares what, Lock together, Debug for the whole mesh and fixes across all platforms (#344, #246).

@alexfoxtm: the phone's Displays & desktops, sharper pinch to zoom, touchpad feedback, the Connection troubleshooter, the socket plumbing behind them, a Mac with no display, sleep and wake, and many fixes (#264, #286, #288, #289, #303, #219, #280, #284, #294, #301, #269, #270, #271, #299, #300, #304, #307).

@benzntech: the phone's camera (#48), Developer ID signing and notarization (#40) and the Mac's downloads (#39).

@DevPsycho-07: the phone as a remote (#44), screenshots across the clipboard (#45), phone window controls (#46) and phone fixes (#43).

And everyone else who sent a pull request:

@VISHVAJITH-REDDY: Full KVM, Multi-device, Messenger and logging fixes, and notarizing the DMG (#338, #340, #341, #342, #343)

@hughesyadaddy: the fast input lane in Multi-device, one link per pair of computers, Ctrl+Space on the Mac (#274, #275, #243, #129)

@ari7hkm: pairing lockout (#138) and the DPAPI-sealed passphrase (#139)

@Southertly: Simplified Chinese (#110) and Windows fixes (#106–#109)

@youyouhdhd: Windows screen capture with the real pointer and several networks (#235, #236)

@pengusto: cursor portals (#177)

@jairo-ab: languages for the phone and the web (#156)

@ShivanshuKantPrasad: the Nix flake brought up to date with Full KVM on NixOS (#281); @m-uvex: the first Nix flake and NixOS module (#37)

@cashflowbeatz: session, input and transfer fixes (#117)

@Ahmedcodedk: Wayland fixes (#113, #120)

@VighneshKunjir: safer received files (#78–#80)

@atse25029-collab: WhatsApp and Instagram in phone windows (#42) and the arrow-keys swipe (#82)

@philopaterwaheed: Cursor lock (#49)

@ghustanov: wireless debugging's auto-off (#31) and the Mac helpers' Info.plist (#30)

@Jay-Prajapati01: signed Windows installers (#13)

@OAK06 (#318), @vullnetlimani (#334), @DistroAgnostic (#268), @GlazeCookie (#95), @iiiiiuri (#85), @AmriteshKhare (#76), @jayden99236 (#71)

And thanks to everyone who reports problems and shares ideas in the issues.

Parts are adapted from DeskPad (MIT). See THIRD_PARTY_NOTICES for details.

The AirPlay receiver (Windows and Linux) is adapted from UxPlay and the projects it builds on; see THIRD_PARTY_NOTICES. AirPlay, Apple TV, iPhone, iPad and Mac are trademarks of Apple Inc. TwinDesk is not affiliated with or endorsed by Apple.

Sponsor this project

Contributors

Footer navigation

Manage cookies

Do not share my personal information

![图片 1](https://repository-images.githubusercontent.com/1418204810/a73fe1f6-846a-4c2d-b84c-8d01715bfc8e)

![图片 2](https://github.githubassets.com/assets/platform-025c223913033b6d.webp)

![图片 3](https://github.githubassets.com/assets/platform-dark-5652b3fee35ced8b.webp)

![图片 4](https://github.githubassets.com/assets/copilot-200a1ebea10c78ed.webp)

![图片 5](https://github.githubassets.com/assets/copilot-dark-16171b0d3080e70f.webp)

![图片 6](https://github.githubassets.com/assets/changelog-f3cfe2d3a6b4818b.webp)

![图片 7](https://github.githubassets.com/assets/changelog-dark-8aa733db00350e61.webp)

![图片 8](https://github.githubassets.com/assets/universe-9af583553ea01049.webp)

![图片 9](https://img.shields.io/github/v/release/InukaAsith/TwinDesk?label=version&color=4b8bff)

![图片 10](https://img.shields.io/badge/macOS-13%2B-black)

![图片 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)

![图片 12](https://img.shields.io/badge/Linux-X11%20%7C%20Wayland-f0a30a)

![图片 13](https://img.shields.io/badge/Android-10%2B-3ddc84)

![图片 14](https://img.shields.io/badge/iPhone%20%26%20iPad-iOS%2016%2B-1c8bd6)

![图片 15](https://img.shields.io/badge/Web-any%20browser-5e5ce6)

![图片 16](https://img.shields.io/badge/license-GPL--3.0-blue)

![图片 17](https://img.shields.io/github/downloads/inukaasith/twindesk/total)

![图片 18](https://img.shields.io/badge/Intel-.dmg-555555?style=for-the-badge)

![图片 19](https://img.shields.io/badge/Homebrew-cask-fbb040?style=for-the-badge)

![图片 20](https://img.shields.io/badge/x64-Installer-0078d4?style=for-the-badge)



---
原文链接：https://github.com/InukaAsith/TwinDesk
