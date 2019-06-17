<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD026 -->
<!-- markdownlint-disable MD033 -->


- [1. General](#1-General)
  - [1.1. Q: What is TVirl?](#11-Q-What-is-TVirl)
  - [1.2. Q: Which IPTV service is used by TVirl?](#12-Q-Which-IPTV-service-is-used-by-TVirl)
- [2. Download and installation](#2-Download-and-installation)
  - [2.1 Q: TVirl's requirements](#21-Q-TVirls-requirements)
  - [2.2. Q: How I can download TVirl?](#22-Q-How-I-can-download-TVirl)
  - [2.3. Q: Can you provide APK to download?](#23-Q-Can-you-provide-APK-to-download)
  - [2.4. Q: How I can download beta version?](#24-Q-How-I-can-download-beta-version)
  - [2.5: Q: How I can join alpha testing?](#25-Q-How-I-can-join-alpha-testing)
- [3. Devices and Compatibility](#3-Devices-and-Compatibility)
  - [3.1. Q: What devices work with TVirl?](#31-Q-What-devices-work-with-TVirl)
  - [3.2. Q: Why I can not download TVirl from Play Store for my *Android TV Box*?](#32-Q-Why-I-can-not-download-TVirl-from-Play-Store-for-my-Android-TV-Box)
  - [3.3. Q: Can I use TVirl with Amazon Fire TV?](#33-Q-Can-I-use-TVirl-with-Amazon-Fire-TV)
  - [3.4. Q: Why TVirl can not work with other Android devices?](#34-Q-Why-TVirl-can-not-work-with-other-Android-devices)
  - [3.5. Q: Any chances to get it working on my box/Fire TV?](#35-Q-Any-chances-to-get-it-working-on-my-boxFire-TV)
- [4. Initial setup](#4-Initial-setup)
- [5. Interface](#5-Interface)
  - [5.1. Q: Why It looks different from your screenshots on my TV?](#51-Q-Why-It-looks-different-from-your-screenshots-on-my-TV)
  - [5.2 Q: Please change "element X" (EPG, Channel info top bar, ...) in the interface](#52-Q-Please-change-%22element-X%22-EPG-Channel-info-top-bar--in-the-interface)
- [6. Subscriptions](#6-Subscriptions)
  - [6.1. Q: What's difference between "Plus" and "Supporter"?](#61-Q-Whats-difference-between-%22Plus%22-and-%22Supporter%22)
  - [6.2. Q: What's included with subscriptions?](#62-Q-Whats-included-with-subscriptions)
- [7. TVirl development](#7-TVirl-development)
  - [7.1. Q: Is TVrl open-sourced?](#71-Q-Is-TVrl-open-sourced)
  - [7.2. Q: How I can contribute to TVirl development?](#72-Q-How-I-can-contribute-to-TVirl-development)
- [8. Playlists and M3U tags](#8-Playlists-and-M3U-tags)
  - [8.1 Q: What playlists are supported?](#81-Q-What-playlists-are-supported)
  - [8.2 Q: Why channels titles have abra-cadabra?](#82-Q-Why-channels-titles-have-abra-cadabra)
- [9. Features](#9-Features)
  - [9.1 Does TVirl supports automatic playlist/EPG update?](#91-Does-TVirl-supports-automatic-playlistEPG-update)
  - [9.2 Does TVirl supports channels grouping?](#92-Does-TVirl-supports-channels-grouping)
- [10. EPG formats and tags](#10-EPG-formats-and-tags)
- [11. Android TV features support](#11-Android-TV-features-support)
  - [11.1 Q: Does TVirl support parental control or content rating?](#111-Q-Does-TVirl-support-parental-control-or-content-rating)
- [12. Issues](#12-Issues)
  - [12.1 Channel 'X' I have in my playlist is missing](#121-Channel-X-I-have-in-my-playlist-is-missing)
  - [12.2 Why my channels aren't grouped to categories?](#122-Why-my-channels-arent-grouped-to-categories)

### 1. General

#### 1.1. Q: What is TVirl?

*TVirl* is "TV Input Service" app for Android TV, which integrates **IPTV** playlists to Android TV system's TV App.

TVirl is not standalone application and it works inside system's TV App like [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv) from Google.

If your device does not have it (or replacement in case of Sony/Philips/?) pre-installed, please install it from [Play Store](https://play.google.com/store/apps/details?id=com.google.android.tv).

#### 1.2. Q: Which IPTV service is used by TVirl?

TVirl does not provide any IPTV service by itself. But any service with playlists in M3U format you own can be used with TVirl.

### 2. Download and installation

#### 2.1 Q: TVirl's requirements

- [Android TV device](#31-Q-What-devices-work-with-TVirl)
- [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv) app installed or it's analogue from OEM (Sony/Philips). In most cases it's pre-installed but hidden from launcher before TVirl or other "TV input service" is installed.

#### 2.2. Q: How I can download TVirl?

You can download TVirl from [Play Store](http://bit.ly/2Cspkc1)

#### 2.3. Q: Can you provide APK to download?

Available via [ApkMirror](http://bit.ly/2CFm2T0).

Please prefer installation from [Play Store](http://bit.ly/2Cspkc1). If Play Store says that your device is not supported - most probably your device is not "Android TV" and TVirl can not work without additional device preparations. Please read [Devices and Compatibility](#DevicesandCompatibility) section.

#### 2.4. Q: How I can download beta version?

You can join Beta testing program via [TVirl's page in Play Store](http://bit.ly/2OmXNxh)

#### 2.5: Q: How I can join alpha testing?

To join alpha testing - please send error report with logs attached (**mandatory**) from TVirl's settings. After getting confirmation that you are successfully added - you will start getting alpha builds from Play Store.

### 3. Devices and Compatibility

#### 3.1. Q: What devices work with TVirl?

All [**Android TV**](https://www.android.com/tv/) devices are supported. Please note, that **Android TV** is special variant of Android and it different from mobile version of Android.

Most popular devices are:

- Sony TVs with Android TV
- NVidia Shield
- Xiaomi MiBox, MiBox S (International version)
- Philips TVs
- ... check other devices on https://www.android.com/tv/

#### 3.2. Q: Why I can not download TVirl from Play Store for my *Android TV Box*?

Most probably your device does not use **Android TV** (special variant of Android) but mobile version of Android instead. There are a lot of "android tv boxes" which are "tv boxes" with mobile version of Android.

#### 3.3. Q: Can I use TVirl with Amazon Fire TV?

Same as with "Android boxes". Android TV is required.
But there are workarounds.

#### 3.4. Q: Why TVirl can not work with other Android devices?

Android TV provides additional applications and services which are missing from other Android variants:

- Tv Input Framework
- TV App (like [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv) from Google)

#### 3.5. Q: Any chances to get it working on my box/Fire TV?

Technically speaking if TV App like "[Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)" and related "live tv" services are installed on device - TVirl will work.

You can search if there're any custom firmware for your device.

Another option is **TVStock** from [https://opengapps.org/](https://opengapps.org/)

```text
WARNING:
Please perform any device modifications on your own risk!
```

### 4. Initial setup

Before initial playlist installation **system TV app** (*Live Channels* or it's replacement) should be opened at least once. TVirl will open it automatically.

If there is no pre-installed *TV App* on device or TVirl fails to open it - please install it first ([TVirl's requirements](#21-Q-TVirls-requirements)).

<!-- TODO: video with Live Channels app opened first -->
<!-- TODO: video with Live Channels app opened through TVirl -->

### 5. Interface

#### 5.1. Q: Why It looks different from your screenshots on my TV?

Different OEMs provide different TV apps on their devices. For example *NVidia Shield* and *Xiaomi MiBox* use standard TV app from google: [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv). But Sony and Philips use their own implementation of TV App with own interface.

#### 5.2 Q: Please change "element X" (EPG, Channel info top bar, ...) in the interface

It's not possible.

TVirl works inside system TV App and whole interface is provided by this app. On top of that different systems have different UI:

- Sony:<br>
![Guide on Sony](img/guide_sony_epg.jpeg)<br>(courtesy of androidtv.news)
- NVidia Shield with Live Channels from Google:<br>
![EPG using Live Channels](img/live_channels_epg.jpg)

### 6. Subscriptions

#### 6.1. Q: What's difference between "Plus" and "Supporter"?

"*Plus*" is fully functional subscription which unlocks all additional features available in TVirl.

"*Subscriber*" is purely a voluntary contribution if you have enjoyed my work and want to support TVirl's further development. As my Thank You you will get ***early preview*** access to all new features while they are in development.

#### 6.2. Q: What's included with subscriptions?

"*Plus*" started with Automatic update of playlist/EPG, but there are other features planned for subscribers.

Features          | Plus  | Supporter
----------------- | ----- | -----------
Auto-update       | +     | +
... other to come | +     | +
Early preview     |       | +

### 7. TVirl development

#### 7.1. Q: Is TVrl open-sourced?

No, TVirl is not open sourced.

#### 7.2. Q: How I can contribute to TVirl development?

- TVirl localization to (En/Ru provided out of the box)
- FAQ translation
- Sony-specific screenshots/gifs for this Faq

### 8. Playlists and M3U tags

#### 8.1 Q: What playlists are supported?

TVirl supports playlists in [M3U format](https://en.wikipedia.org/wiki/M3U).

#### 8.2 Q: Why channels titles have abra-cadabra?

Most probably your playlist uses non-UTF8 encoding. Please open it using editor like [Notepad++](https://notepad-plus-plus.org/) or [Sublime Text](https://www.sublimetext.com/), save your playlist with UTF-8 encoding and install playlist once again.

![Save as UTF8 in Sublime Text](img/sublime_save_as.png)

### 9. Features

#### 9.1 Does TVirl supports automatic playlist/EPG update?

Yes. It's available with [Plus Subscription](#5-subscriptions)

#### 9.2 Does TVirl supports channels grouping?

Since TVirl [integrates to system TV App](#1-general) it has all limitations system ([TV Input Framework](https://source.android.com/devices/tv)) applies:

- Grouping works per-program. So if there is no programs in EPG - grouping won't work
- Android TV provides only **GENRES** grouping
- Android TV allows **GENRES** only from [it's canonical list of genres](https://developer.android.com/reference/android/media/tv/TvContract.Programs.Genres#summary) (upper-cased!)

Supported tags:

```text
#EXTINF:-1 group-title="MOVIES", Best Movies
http://example.com/best.m3u8

#EXTINF:-1 groups="MOVIES|COMEDY", Best Movies 2
http://example.com/best2.m3u8

#EXTINF:-1, Best Music
#EXTGRP:MUSIC
http://example.com/best3.m3u8
```

This is how *genres* grouping looks in Live Channels:

![Programs grouping by Genre in Live Channels](img/live_channels_genres_grouping.jpeg)

### 10. EPG formats and tags

<!-- TODO: -->
...

### 11. Android TV features support

<!-- TODO: -->
...

#### 11.1 Q: Does TVirl support parental control or content rating?

<!-- TODO: -->
...

### 12. Issues

#### 12.1 Channel 'X' I have in my playlist is missing

Android TV automatically disables newly added channels except initial playlist installation. You have to enable them by your own from TV app (Live Channels) or system settings (Sony)

<!-- TODO: animated gifs -->

#### 12.2 Why my channels aren't grouped to categories?

TVirl supports grouping in the way Android TV allows it to, but it's different from grouping implemented in standalone apps. [Read about Genres grouping.](#82-does-tvirl-supports-channels-grouping)

<!-- /TOC -->
