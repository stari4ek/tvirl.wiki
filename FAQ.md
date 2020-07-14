- [1. General](#1-general)
  - [1.1. Q: What is TVirl?](#11-q-what-is-tvirl)
  - [1.2. Q: Which IPTV service is used by TVirl?](#12-q-which-iptv-service-is-used-by-tvirl)
- [2. Download and installation](#2-download-and-installation)
  - [2.1 Q: TVirl's requirements](#21-q-tvirls-requirements)
  - [2.2. Q: How I can download TVirl?](#22-q-how-i-can-download-tvirl)
  - [2.3. Q: Can you provide APK to download?](#23-q-can-you-provide-apk-to-download)
  - [2.4. Q: How I can download beta version?](#24-q-how-i-can-download-beta-version)
  - [2.5: Q: How I can join alpha testing?](#25-q-how-i-can-join-alpha-testing)
- [3. Devices and Compatibility](#3-devices-and-compatibility)
  - [3.1. Q: What devices work with TVirl?](#31-q-what-devices-work-with-tvirl)
  - [3.2. Q: Why I cannot download TVirl from Play Store for my *Android TV Box*?](#32-q-why-i-cannot-download-tvirl-from-play-store-for-my-android-tv-box)
  - [3.3. Q: Can I use TVirl with Amazon Fire TV?](#33-q-can-i-use-tvirl-with-amazon-fire-tv)
  - [3.4. Q: Why TVirl can not work with other Android devices?](#34-q-why-tvirl-can-not-work-with-other-android-devices)
  - [3.5. Q: Any chances to get it working on my box/Fire TV?](#35-q-any-chances-to-get-it-working-on-my-boxfire-tv)
- [4. Initial setup](#4-initial-setup)
- [5. Interface](#5-interface)
  - [5.1. Q: Why It looks different from your screenshots on my TV?](#51-q-why-it-looks-different-from-your-screenshots-on-my-tv)
  - [5.2 Q: Please change 'element X' (EPG, Channel info top bar, ...) in the interface](#52-q-please-change-element-x-epg-channel-info-top-bar--in-the-interface)
- [6. Subscriptions](#6-subscriptions)
  - [6.1. Q: What's difference between 'Plus' and 'Supporter'?](#61-q-whats-difference-between-plus-and-supporter)
  - [6.2. Q: What's included with subscriptions?](#62-q-whats-included-with-subscriptions)
- [7. TVirl development](#7-tvirl-development)
  - [7.1. Q: Is TVrl open-sourced?](#71-q-is-tvrl-open-sourced)
  - [7.2. Q: How I can contribute to TVirl development?](#72-q-how-i-can-contribute-to-tvirl-development)
  - [7.3 Q: Is TVirl translated to my language?](#73-q-is-tvirl-translated-to-my-language)
- [8. Playlists and M3U tags](#8-playlists-and-m3u-tags)
  - [8.1 Q: What playlists are supported?](#81-q-what-playlists-are-supported)
  - [8.2 Q: Why channels titles have abra-cadabra?](#82-q-why-channels-titles-have-abra-cadabra)
- [9. Features](#9-features)
  - [9.1 Does TVirl support automatic playlist/EPG update?](#91-does-tvirl-support-automatic-playlistepg-update)
  - [9.2 Does TVirl support channels grouping?](#92-does-tvirl-support-channels-grouping)
  - [9.3 Does TVirl support catch-up?](#93-does-tvirl-support-catch-up)
- [10. EPG formats](#10-epg-formats)
- [11. Android TV features support](#11-android-tv-features-support)
  - [11.1 Does TVirl support HOME screen integration?](#111-does-tvirl-support-home-screen-integration)
  - [11.2 Q: Does TVirl support catch-up?](#112-q-does-tvirl-support-catch-up)
  - [11.3 Q: Does TVirl support parental control or content rating?](#113-q-does-tvirl-support-parental-control-or-content-rating)
  - [11.4 Q: What is Tunneled playback?](#114-q-what-is-tunneled-playback)
- [12. Issues](#12-issues)
  - [12.1 Channel 'X' I have in my playlist is missing](#121-channel-x-i-have-in-my-playlist-is-missing)
  - [12.2 Why my channels aren't grouped to categories?](#122-why-my-channels-arent-grouped-to-categories)

### 1. General

#### 1.1. Q: What is TVirl?

*TVirl* is "TV Input Service" app for Android TV, which integrates **IPTV**
playlists to Android TV system's TV App.

TVirl is not standalone application and it works inside system's TV App like
[Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
from Google.

If your device does not have it (or replacement in case of Sony/Philips/?)
pre-installed, please install it from [Play Store](https://play.google.com/store/apps/details?id=com.google.android.tv).

#### 1.2. Q: Which IPTV service is used by TVirl?

TVirl does not provide any IPTV service by itself. But any service with
playlists in M3U format you own can be used with TVirl.

### 2. Download and installation

#### 2.1 Q: TVirl's requirements

- [Android TV device](#31-q-what-devices-work-with-tvirl)
- [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
  app installed or it's analogue from OEM (Sony/Philips).
  In most cases it's pre-installed but hidden from launcher before TVirl or other
  "TV input service" is installed.

#### 2.2. Q: How I can download TVirl?

You can download TVirl from [Play Store](http://bit.ly/2Cspkc1)

#### 2.3. Q: Can you provide APK to download?

Available via [ApkMirror](http://bit.ly/2CFm2T0).

Please prefer installation from [Play Store](http://bit.ly/2Cspkc1).
If PlayStore says that your device is not supported - most probably your device
is not "Android TV" and TVirl can not work without additional device
preparations.
Please read [Devices and Compatibility](#3-devices-and-compatibility) section.

#### 2.4. Q: How I can download beta version?

You can join Beta testing program via [TVirl's page in Play Store](http://bit.ly/2OmXNxh)

#### 2.5: Q: How I can join alpha testing?

To join alpha testing - please send error report with logs attached (**mandatory**)
from TVirl's settings. After getting confirmation that you are successfully added
you will start getting alpha builds from Play Store.

### 3. Devices and Compatibility

#### 3.1. Q: What devices work with TVirl?

All [**Android TV**](https://www.android.com/tv/) devices are supported. Please note,
that **Android TV** is special variant of Android and it different from mobile version
of Android.

Most popular devices are:

- Sony TVs with Android TV
- NVidia Shield
- Xiaomi MiBox, MiBox S (International version)
- Philips TVs
- ... check other devices on <https://www.android.com/tv/>

#### 3.2. Q: Why I cannot download TVirl from Play Store for my *Android TV Box*?

Most probably your device does not use **Android TV** (special variant of Android)
but mobile version of Android instead. There are a lot of "android tv boxes" which
are "tv boxes" with mobile version of Android.

#### 3.3. Q: Can I use TVirl with Amazon Fire TV?

Same as with "Android boxes". Android TV is required.
But there are workarounds.

#### 3.4. Q: Why TVirl can not work with other Android devices?

Android TV provides additional applications and services which are missing from
other Android variants:

- Tv Input Framework
- TV App (like [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
  from Google)

#### 3.5. Q: Any chances to get it working on my box/Fire TV?

Technically speaking if TV App like "[Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)"
and related "live tv" services are installed on device - TVirl will work.

You can search if there're any custom firmware for your device.

Another option is **TVStock** from [https://opengapps.org/](https://opengapps.org/)

```text
WARNING:
Please perform any device modifications on your own risk!
```

### 4. Initial setup

Before initial playlist installation **system TV app** (*Live Channels* or it's
replacement) should be opened at least once. TVirl will open it automatically.

If there is no pre-installed *TV App* on device or TVirl fails to open it - please
install it first ([TVirl's requirements](#21-q-tvirls-requirements)).

<!-- TODO: video with Live Channels app opened first -->
<!-- TODO: video with Live Channels app opened through TVirl -->

### 5. Interface

#### 5.1. Q: Why It looks different from your screenshots on my TV?

Different OEMs provide different TV apps on their devices. For example *NVidia Shield*
and *Xiaomi MiBox* use standard TV app from google: [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv).
But Sony and Philips use their own implementation of TV App with own interface.

#### 5.2 Q: Please change 'element X' (EPG, Channel info top bar, ...) in the interface

It's not possible.

TVirl works inside system TV App and whole interface is provided by this app.
On top of that different systems have different UI:

- Sony:<br>
![Guide on Sony](img/guide_sony_epg.jpg)<br>(courtesy of androidtv.news)
- NVidia Shield with Live Channels from Google:<br>
![EPG using Live Channels](img/live_channels_epg.jpg)

### 6. Subscriptions

#### 6.1. Q: What's difference between 'Plus' and 'Supporter'?

"*Plus*" is fully functional subscription which unlocks all additional features
available in TVirl.

"*Subscriber*" is purely a voluntary contribution if you have enjoyed my work and
want to support TVirl's further development. As my Thank You you will get
***early preview*** access to all new features while they are in development.

#### 6.2. Q: What's included with subscriptions?

"*Plus*" started with Automatic update of playlist/EPG, but there are other
features planned for subscribers.

Features          | Plus  | Supporter
----------------- | ----- | -----------
Auto-update       | +     | +
... other to come | +     | +
Early preview     |       | +

### 7. TVirl development

#### 7.1. Q: Is TVrl open-sourced?

No, TVirl is not open sourced.

#### 7.2. Q: How I can contribute to TVirl development?

- [TVirl localization](#73-q-is-tvirl-translated-to-my-language)
- FAQ translation
- Sony-specific screenshots/gifs for this FAQ

#### 7.3 Q: Is TVirl translated to my language?

TVirl is already translated to:

- English
- Russian
- Ukrainian
- Swedish
- Spanish
- Chinese
- Polish
- and partially for some other languages (Bulgarian, Dutch, French, ...)

[Localization project](https://tvirl.app/translate) is public and anyone can
contribute to it (registration is required).

### 8. Playlists and M3U tags

#### 8.1 Q: What playlists are supported?

TVirl supports playlists in [M3U format](https://en.wikipedia.org/wiki/M3U).

#### 8.2 Q: Why channels titles have abra-cadabra?

Most probably your playlist uses non-UTF8 encoding.
How to fix:

- Select proper encoding from playlist settings during playlist installation:<br>
![Select encoding for M3U playlist](img/playlist_encoding.png)
- Convert playlist file to use UTF-8.
  Edit playlist using editor like [Notepad++](https://notepad-plus-plus.org/) or
  [Sublime Text](https://www.sublimetext.com/), save your playlist with UTF-8 encoding
  and install playlist once again.<br>
![Save as UTF8 in Sublime Text](img/sublime_save_as.png)

### 9. Features

#### 9.1 Does TVirl support automatic playlist/EPG update?

Yes. It's available with [Plus Subscription](#6-subscriptions)

#### 9.2 Does TVirl support channels grouping?

Since TVirl [integrates to system TV App](#1-general) it has all limitations system
([TV Input Framework](https://source.android.com/devices/tv)) applies:

- Grouping works per-program. So if there are no programs in EPG - grouping
  won't work
- Android TV provides only **GENRES** grouping
- Android TV allows **GENRES** only from [it's canonical list of genres](https://developer.android.com/reference/android/media/tv/TvContract.Programs.Genres#summary)
  (upper-cased!)

Supported M3U tags:

```text
#EXTINF:-1 group-title="MOVIES", Best Movies
http://example.com/best.m3u8

#EXTINF:-1 groups="MOVIES|COMEDY", Best Movies 2
http://example.com/best2.m3u8

#EXTINF:-1, Best Music
#EXTGRP:MUSIC
http://example.com/best3.m3u8
```

This is how *genres* grouping works in *Live Channels*:<br>
[![TVirl Genres Mapping](https://yt-embed.herokuapp.com/embed?v=Sa4w1zzN0b8)](https://www.youtube.com/watch?v=Sa4w1zzN0b8)

#### 9.3 Does TVirl support catch-up?

Starting from **0.5.0.0** TVirl supports catch-up types:

- **default**
- **append**
- **shift**
- **flussonic**

TVirl implements next Android TV features to integrate catch-up to system *TV App*:

- **Time-shift** support. Ability to pause/resume playback or seek to the start
of a current or archived program.<br>
![Time-shift controls in Live Channels](img/live_channels_time_shift_panel.png)
- **Recording**. Ability to add current program (from the current moment)<br>
![Record current program in Live Channels](img/live_channels_record_current.png)
or future program to DVR.<br>
![Recordable program in Live Channels](img/live_channels_program_recordable.png)
And play it later.<br>
![DVR in Live Channels](img/live_channels_dvr.png)
Please note, that all "recorded" catch-up programs will be available while they are
available via catch-up service (usually 1, 3 or 7 days).
- Programs **archive**. All available archive programs for a currently playing channel
can be automatically added to DVR.
Please check *Settings > Catch-up > "Automatically add to DVR"* preferences.

Please check next video showcasing catch-up integration:<br>
[![TVirl catch-up support](https://yt-embed.herokuapp.com/embed?v=6jeXYHvJ4-4)](https://www.youtube.com/watch?v=6jeXYHvJ4-4)

### 10. EPG formats

TVirl supports:

- **XmlTv** (plain or packed to *zip*, *gz*).
  For example: *epg.xml, epg.xml.zip, epg.xml.gz*.
- **JTV** (ndx+pdt files packed to zip)
- **Logo archive** with images in *png*, *jpg* formats inside it.

### 11. Android TV features support

#### 11.1 Does TVirl support HOME screen integration?

TVirl supports integration to HOME screen through system TV App like *Live Channels*:
![HOME integration through Live Channels](img/live_channels_home_integration.jpg)
On Android TV with version prior 8.0 all recomendations go to single row.

Requirements:

- TVirl version **0.4.2.0** or higher
- Playlist installed with option turned on

*Live Channels* applies next prerequisites to recommend **programs** to HOME screen:

- program has poster (it's own or channels one)
- program passes parental control check
- program has at least 10 minutes left and this is more than 10% of it's duration
- recommendations are re-evalutated each 10 minutes
- programs you watch periodically or watch the most will get higher chance to be
  recommended

[![TVirl integration to home screen via Live Channels](https://yt-embed.herokuapp.com/embed?v=QdRZkfMUZKE)](https://www.youtube.com/watch?v=QdRZkfMUZKE)

#### 11.2 Q: Does TVirl support catch-up?

[Yes, it does](#93-does-tvirl-support-catch-up)

#### 11.3 Q: Does TVirl support parental control or content rating?

<!-- TODO: -->
...

#### 11.4 Q: What is Tunneled playback?

"Tunneled video playback" ([Documentation on https://source.android.com](https://source.android.com/devices/tv/multimedia-tunneling))
is **optional** feature intended for Android TVs which can bring better
audio/video synchronization (AV sync) and smoother playback on TVs which support
it.

Devices which support tunneled playback (have proper system decoders) are:

- Sony TV

TVirl supports it starting with [0.4.2.0](https://tvirl.app/changelog/en/0.4.2.0/)
and it can be enabled in settings: *Settings > Playback > Expert > Decoders >
"Tunneled playback"*

### 12. Issues

#### 12.1 Channel 'X' I have in my playlist is missing

Android TV automatically disables newly added channels except initial playlist installation.
You have to enable them by your own from TV app (Live Channels) or system settings
(Sony)

<!-- TODO: animated gifs -->

#### 12.2 Why my channels aren't grouped to categories?

TVirl supports grouping in the way Android TV allows it to, but it's different from
grouping implemented in standalone apps. [Read about Genres grouping.](#92-does-tvirl-support-channels-grouping)

<!-- /TOC -->
