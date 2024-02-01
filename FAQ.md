- [General](#general)
  - [Q: What is TVirl?](#q-what-is-tvirl)
  - [Q: Which IPTV service is used by TVirl?](#q-which-iptv-service-is-used-by-tvirl)
- [Download and installation](#download-and-installation)
  - [TVirl's requirements](#tvirls-requirements)
  - [Q: How I can download TVirl?](#q-how-i-can-download-tvirl)
  - [Q: Can you provide APK to download?](#q-can-you-provide-apk-to-download)
  - [Q: How I can download beta version?](#q-how-i-can-download-beta-version)
  - [Q: How I can join alpha testing?](#q-how-i-can-join-alpha-testing)
- [Devices and Compatibility](#devices-and-compatibility)
  - [Q: What devices work with TVirl?](#q-what-devices-work-with-tvirl)
  - [Q: Why I cannot download TVirl from Play Store for my *Android TV Box*?](#q-why-i-cannot-download-tvirl-from-play-store-for-my-android-tv-box)
  - [Q: Can I use TVirl with Amazon Fire TV?](#q-can-i-use-tvirl-with-amazon-fire-tv)
  - [Q: Why TVirl can't work with other Android devices?](#q-why-tvirl-cant-work-with-other-android-devices)
  - [Q: Any chances to get it working on my box/Fire TV?](#q-any-chances-to-get-it-working-on-my-boxfire-tv)
- [Initial setup](#initial-setup)
- [Interface](#interface)
  - [Q: Why does it look different on screenshots compared to my TV?](#q-why-does-it-look-different-on-screenshots-compared-to-my-tv)
  - [Q: Please change 'element X' (EPG, Channel info top bar, ...) in the interface](#q-please-change-element-x-epg-channel-info-top-bar--in-the-interface)
- [Subscriptions](#subscriptions)
  - [Q: What's the difference between 'Plus' and 'Supporter'?](#q-whats-the-difference-between-plus-and-supporter)
  - [Q: What's included with subscriptions?](#q-whats-included-with-subscriptions)
- [TVirl development](#tvirl-development)
  - [Q: Is TVrl open-sourced?](#q-is-tvrl-open-sourced)
  - [Q: How I can contribute to TVirl development?](#q-how-i-can-contribute-to-tvirl-development)
  - [Q: Is TVirl translated to my language?](#q-is-tvirl-translated-to-my-language)
- [Playlists and M3U tags](#playlists-and-m3u-tags)
  - [Q: Which playlists are supported?](#q-which-playlists-are-supported)
  - [Q: Why do channel titles have abra-cadabra?](#q-why-do-channel-titles-have-abra-cadabra)
- [Features](#features)
  - [Q: Does TVirl support automatic playlist/EPG update?](#q-does-tvirl-support-automatic-playlistepg-update)
  - [Q: Does TVirl support channels grouping?](#q-does-tvirl-support-channels-grouping)
  - [Q: Does TVirl support custom HTTP headers?](#q-does-tvirl-support-custom-http-headers)
  - [Q: Does TVirl support catch-up?](#q-does-tvirl-support-catch-up)
- [EPG formats](#epg-formats)
- [Android TV features support](#android-tv-features-support)
  - [Q: Does TVirl support HOME screen integration?](#q-does-tvirl-support-home-screen-integration)
  - [Q: Does TVirl support parental control or content rating?](#q-does-tvirl-support-parental-control-or-content-rating)
  - [Q: What is Tunneled playback?](#q-what-is-tunneled-playback)
- [Issues](#issues)
  - [Q: Channel 'X' I have in my playlist is missing](#q-channel-x-i-have-in-my-playlist-is-missing)
  - [Q: Why aren't my channels aren't grouped into categories?](#q-why-arent-my-channels-arent-grouped-into-categories)

### General

#### Q: What is TVirl?

*TVirl* is "TV Input Service" app for Android TV, which integrates **IPTV**
playlists to Android TV system's TV App.

TVirl is not standalone application, and it works inside system's TV App like
[Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
from Google.

If your device does not have it (or replacement in case of Sony/Philips/TCL/MiTV)
pre-installed, please install it from [Play Store](https://play.google.com/store/apps/details?id=com.google.android.tv).

#### Q: Which IPTV service is used by TVirl?

TVirl does not provide any IPTV service by itself. But any service with
playlists in M3U format you own can be used with TVirl.

### Download and installation

#### TVirl's requirements

- [Android TV device](#q-what-devices-work-with-tvirl).
- [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
  app installed or it's analogue from OEM (Sony/Philips).
  In most cases it's pre-installed but hidden from the launcher before TVirl or other
  "TV input service" is installed.

#### Q: How I can download TVirl?

You can download TVirl from [Play Store](http://bit.ly/2Cspkc1)

#### Q: Can you provide APK to download?

Available via [ApkMirror](http://bit.ly/2CFm2T0).

Please prefer installation from [Play Store](http://bit.ly/2Cspkc1).
If PlayStore says that your device is not supported – most probably your device
is not "Android TV" and TVirl cannot work without additional device
preparations.
Please read [Devices and Compatibility](#devices-and-compatibility) section.

#### Q: How I can download beta version?

You can join Beta testing program via [TVirl's testing page in Play Store](http://bit.ly/2OmXNxh)

#### Q: How I can join alpha testing?

To join alpha testing - please send error report with logs attached (**mandatory**)
from TVirl's settings. After getting confirmation that you are successfully added
you will start getting alpha builds from Play Store.

### Devices and Compatibility

#### Q: What devices work with TVirl?

All [**Android TV**](https://www.android.com/tv/) devices are supported.
Please note, that **Android TV** is special variant of Android and it is different
from mobile version of Android.

Most popular devices are:

- NVidia Shield;
- Xiaomi MiBox, MiBox S (International version), MiTV Stick;
- Chromecast with Google TV
- Sony TVs with Android TV;
- Philips TVs;
- ... check other devices on <https://www.android.com/tv/>

#### Q: Why I cannot download TVirl from Play Store for my *Android TV Box*?

Most probably your device does not use **Android TV** (special variant of Android)
but mobile version of Android instead. There are a lot of "android tv boxes" which
are "tv boxes" with mobile version of Android.

#### Q: Can I use TVirl with Amazon Fire TV?

Please check [how to bypass Amazon restrictions and get TVirl working with Fire OS
Live TV app](https://github.com/aarubui/firetvapkmod/wiki/TVirl-on-Fire-TV-Stick). 

#### Q: Why TVirl can't work with other Android devices?

Android TV provides additional applications and services which are missing from
other Android variants:

- Tv Input Framework;
- TV App (like [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)
  from Google).

#### Q: Any chances to get it working on my box/Fire TV?

Technically speaking if TV App like "[Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)"
and related "live tv" services are installed on device – TVirl will work.

You can search if there is any custom firmware for your device.

Another option is **TVStock** from [https://opengapps.org/](https://opengapps.org/)

---

:warning: Please perform any device modifications on your own risk!

---

### Initial setup

Before initial playlist installation **system TV app** (*Live Channels* or it's
replacement) should be opened at least once. TVirl will open it automatically.

If there is no pre-installed *TV App* on device or TVirl fails to open it - please
install it first ([TVirl's requirements](#tvirls-requirements)).

<!-- TODO: video with Live Channels app opened first -->
<!-- TODO: video with Live Channels app opened through TVirl -->

### Interface

#### Q: Why does it look different on screenshots compared to my TV?

Different OEMs provide different TV apps on their devices. For example *NVidia Shield*
and *Xiaomi MiBox* use standard TV app from Google
([Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv)),
while Sony and Philips provide their own implementation of TV App with
their own interface.

#### Q: Please change 'element X' (EPG, Channel info top bar, ...) in the interface

It's not possible.

TVirl works inside system TV App and the whole interface is provided by this app.
On top of that different systems have different UI:

- Sony:<br>
![Guide on Sony](img/g/sony_epg.gif)
- NVidia Shield with Live Channels from Google:<br>
![EPG using Live Channels](img/g/nvidia_epg.gif)

### Subscriptions

#### Q: What's the difference between 'Plus' and 'Supporter'?

"*Plus*" is a fully functional subscription which unlocks all additional features
available in TVirl.

"*Supporter*" is purely a voluntary contribution if you have enjoyed my work and
want to support TVirl's further development. As my *"Thank You"* you will get
***early preview*** access to all new features while they are in development.

#### Q: What's included with subscriptions?

"*Plus*" started with Automatic update of playlist/EPG, but there are other
features planned for subscribers.

| Features          | Plus | Supporter |
|-------------------|------|-----------|
| Auto-update       | +    | +         |
| ... other to come | +    | +         |
| Early preview     |      | +         |

### TVirl development

#### Q: Is TVrl open-sourced?

No, TVirl is not open sourced.

#### Q: How I can contribute to TVirl development?

- [TVirl localization](#q-is-tvirl-translated-to-my-language)
- FAQ translation
- Sony-specific screenshots/gifs for this FAQ

#### Q: Is TVirl translated to my language?

TVirl is already translated to:

- English;
- Russian;
- Arabic;
- Chinese Simplified;
- Dutch;
- French;
- Italian;
- Polish;
- Portuguese;
- Slovenian;
- Spanish;
- Swedish;
- Turkish;
- Ukrainian;
- Vietnamese;
- and partially for some other languages (Bulgarian, German, Latvian, Lithuanian).

[Localization project](https://tvirl.app/translate) is public and anyone can
contribute to it (registration is required).

### Playlists and M3U tags

#### Q: Which playlists are supported?

TVirl supports playlists in [M3U format](https://en.wikipedia.org/wiki/M3U).
Please check [M3U-dedicated wiki](https://github.com/stari4ek/tvirl/wiki/M3U)
about tags and attributes supported by TVirl.

#### Q: Why do channel titles have abra-cadabra?

Most probably your playlist uses non-UTF8 encoding.
How to fix?

- Select proper encoding from playlist settings during playlist installation:<br>
![Select encoding for M3U playlist](img/playlist_encoding.png)
- (OR) Convert your playlist file to use UTF-8.
  Edit the playlist using editor like [Notepad++](https://notepad-plus-plus.org/)
  or [Sublime Text](https://www.sublimetext.com/),
  save your playlist with UTF-8 encoding and install playlist once again.<br>
![Save as UTF8 in Sublime Text](img/sublime_save_as.png)

### Features

#### Q: Does TVirl support automatic playlist/EPG update?

Yes. It's available with [Plus Subscription](#subscriptions)

#### Q: Does TVirl support channels grouping?

Since TVirl [is integrated to system TV App](#general) it has all limitations system
([and TV Input Framework](https://source.android.com/devices/tv)) applies:

- Grouping works per-program. So if there are no programs in EPG – grouping
  won't work.
- Android TV provides only **GENRES** grouping
- Android TV allows **GENRES** only from [it's canonical list of genres](https://developer.android.com/reference/android/media/tv/TvContract.Programs.Genres#summary)
  (upper-cased!)
- Only some TV Apps support grouping. *Live Channels* does it,
  but *Sony’s TV App* does not.

Supported M3U tags:

```text
#EXTINF:-1 group-title="MOVIES", Best Movies
https://example.com/best.m3u8

#EXTINF:-1 groups="MOVIES|COMEDY", Best Movies 2
https://example.com/best2.m3u8

#EXTINF:-1, Best Music
#EXTGRP:MUSIC
https://example.com/best3.m3u8
```

This is how *genres* grouping works in *Live Channels*:<br>
[![TVirl Genres Mapping](img/yt/genres.png)](https://www.youtube.com/watch?v=Sa4w1zzN0b8)

#### Q: Does TVirl support custom HTTP headers?

You can specify custom `User-Agent` for all streams in TVirl Network settings.

TVirl supports different syntaxes to specify custom HTTP headers for all channels
in a playlist or for each channel individually. Please check it in
[M3U-dedicated wiki](https://github.com/stari4ek/tvirl/wiki/M3U#custom-http-headers).

#### Q: Does TVirl support catch-up?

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
Please note, that all "recorded" catch-up programs are not locally stored,
but available from IPTV service during limited timed (usually 1, 3 or 7 days).
- Program;s **archive**. All available archive programs for a currently playing channel
can be automatically added to DVR.
Please check *Settings > Catch-up > "Automatically add to DVR"* preferences.

Please check next video showcasing catch-up integration:<br>
[![TVirl catch-up support](img/yt/catchup.png)](https://www.youtube.com/watch?v=6jeXYHvJ4-4)

### EPG formats

TVirl supports:

- **XmlTv** (plain or packed to *zip*, *gz*).
  For example: *epg.xml, epg.xml.zip, epg.xml.gz*.
- **JTV** (ndx+pdt files packed to zip)
- **Logo archive** with images in *png*, *jpg* formats inside it.

### Media Playback

#### Q: Does TVirl support DRM playback?

Yes, TVirl supports playback of DRM-protected (*Widevine*, *PlayReady*, *ClearKey*) streams.
Please check supported syntax in 
[M3U-dedicated wiki](https://github.com/stari4ek/tvirl/wiki/M3U#drm)

### Android TV features support

#### Q: Does TVirl support HOME screen integration?

TVirl adds recently watched channels to HOME screen starting from version 0.5.3.0.<br>
![HOME integration on NVidia Shield](img/g/nvidia_home.gif)

On Android TV with version prior 8.0 all recommendations go to single row.

#### Q: Does TVirl support parental control or content rating?

TVirl supports PIN code for channels. You can add it to any channel.
Please choose *Settings TV* > *Parents Control*.

...

#### Q: What is Tunneled playback?

"Tunneled video playback" ([Documentation on https://source.android.com](https://source.android.com/devices/tv/multimedia-tunneling))
is **optional** feature intended for Android TVs which can bring better
audio/video synchronization (AV sync) and smoother playback on TVs which support
it.

Devices which support tunneled playback (have proper system decoders) are:

- Sony TV.

TVirl supports it starting with [0.4.2.0](https://tvirl.app/changelog/en/0.4.2.0/)
and it can be enabled in settings: *Settings > Playback > Expert > Decoders >
"Tunneled playback"*

### Issues

#### Q: Channel 'X' I have in my playlist is missing

Android TV automatically disables newly added channels except initial playlist installation.
You have to enable them on your own from a TV app (Live Channels) or system settings
(Sony)

<!-- TODO: animated gifs -->

#### Q: Why aren't my channels aren't grouped into categories?

TVirl supports grouping in the way Android TV allows it to, but it's different from
grouping implemented in standalone apps. [Read about Genres grouping.](#q-does-tvirl-support-channels-grouping)
