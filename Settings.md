# TVirl Settings and Configuration

This page describes the format and structure of TVirl settings and playlist configurations. These are JSON-based files that can be used to export or import app state (available starting from version **0.6.1.0**).

## File Management

To import or export your playlists and settings, TVirl uses the file manager apps already installed on your device (like Google Drive, X-plore, or other file browsers).

If your device doesn't have a file manager that supports standard Android file operations, TVirl provides a built-in file picker for importing (available on devices with Android 9 and below). For exporting, if no compatible app is found, TVirl will automatically save your files to the **Downloads** folder or offer to share them via other apps.

- [Playlist Configuration](#playlist-configuration)
- [App Settings](#app-settings)

---

## Playlist Configuration

Playlist configuration describes a single IPTV installation. It includes the playlist source, its settings, and associated EPG/Logo resources.

### Format Structure

```json
{
  "versionTag": "tvirl.playlist.v1",
  "playlistUrl": "https://example.com/playlist.m3u",
  "playlistSettings": { ... },
  "epgResources": [
    {
      "resource": "https://example.com/epg.xml.gz",
      "settings": { ... }
    }
  ],
  "logosSettings": { ... }
}
```

### Playlist Configuration (Bundle)

| Field | Type | Description |
|-------|------|-------------|
| `versionTag` | String | Must be `tvirl.playlist.v1`. |
| `playlistUrl` | String (URI) | URL or local path to the M3U playlist. |
| `playlistSettings` | Object | [Playlist Settings](#playlist-settings) |
| `epgResources` | Array | List of [EPG Resources](#epg-resource) |
| `logosSettings` | Object | [Logos Settings](#logos-settings) |

### Playlist Settings

| Field | Type | Description |
|-------|------|-------------|
| `playlistEncoding` | String | Encoding used for M3U file (e.g., "UTF-8", "cp1251"). |
| `loadLogo` | Boolean | Whether to load logos from the playlist. |
| `channelsNumbersOrdering` | Enum | Strategy for channel numbering. |
| `liveTvHomeScreenIntegration` | Boolean | Enable integration with Android TV Home screen previews. |
| `excludeGroups` | Array | List of M3U groups to ignore during installation. |
| `groupsToGenres` | Map<String, Array<String>> | Mapping of M3U groups to canonical Android TV genres. |

#### `groupsToGenres` canonical genres:
- `FamilyKids`
- `Sports`
- `Shopping`
- `Movies`
- `Comedy`
- `Travel`
- `Drama`
- `Education`
- `AnimalWildlife`
- `News`
- `Gaming`
- `Arts`
- `Entertainment`
- `LifeStyle`
- `Music`
- `Premier`
- `TechScience`

#### `channelsNumbersOrdering` values:
- `AUTO_1`: Sequential starting from 1.
- `AUTO_X1`: Sequential starting from 1, formatted as 2 digits (e.g., `01`, `02`).
- `AUTO_XX1`: Sequential starting from 1, formatted as 3 digits (e.g., `001`, `002`).
- `AUTO_XXX1`: Sequential starting from 1, formatted as 4 digits (e.g., `0001`, `0002`).
- `AUTO_0`: Sequential starting from 0.
- `AUTO_X0`: Sequential starting from 0, formatted as 2 digits (e.g., `00`, `01`).
- `AUTO_XX0`: Sequential starting from 0, formatted as 3 digits (e.g., `000`, `001`).
- `AUTO_XXX0`: Sequential starting from 0, formatted as 4 digits (e.g., `0000`, `0001`).
- `FROM_PLAYLIST_TVG_CHNO_TAG`: Use `tvg-chno` attribute from M3U.
- `FROM_PLAYLIST_CH_DURATION`: Use duration field from `#EXTINF` as channel number.

### EPG Resource

| Field | Type | Description |
|-------|------|-------------|
| `resource` | String (URI) | URL or local path to XmlTv or JTV file. |
| `settings` | Object | [EPG Settings](#epg-settings) |

### EPG Settings

| Field | Type | Description |
|-------|------|-------------|
| `timeZoneCorrectionMin` | Integer | Time shift in minutes to apply to EPG programs. |
| `archiveEncoding` | String | Encoding for file names inside zip/gz archives (default: `cp866`). |
| `jtvEncoding` | String | Encoding for JTV files (default: `cp1251`). |
| `loadLogo` | Boolean | Whether to load channel logos from this EPG resource. |
| `loadCategoriesAsGenres` | Boolean | Whether to map XMLTV categories to system genres. |

### Logos Settings

| Field | Type | Description |
|-------|------|-------------|
| `installChannelsLogo` | Boolean | Whether to install logos for channels. |
| `channelsLogoPreferEpg` | Boolean | If true, prefer logos from EPG resources over M3U. |
| `useChannelsLogoForPrograms` | Boolean | Fallback to channel logo if a program has no logo. |

#### Full Playlist Configuration Example:

```json
{
  "versionTag": "tvirl.playlist.v1",
  "playlistUrl": "http://example.com/playlist.m3u",
  "playlistSettings": {
    "playlistEncoding": "UTF-8",
    "loadLogo": true,
    "channelsNumbersOrdering": "AUTO_X1",
    "liveTvHomeScreenIntegration": true,
    "excludeGroups": ["Adult", "Internal"],
    "groupsToGenres": {
      "Movies": ["Movies"],
      "Action": ["Movies", "Drama"],
      "Kids": ["FamilyKids"]
    }
  },
  "epgResources": [
    {
      "resource": "http://example.com/epg.xml.gz",
      "settings": {
        "timeZoneCorrectionMin": 120,
        "archiveEncoding": "cp866",
        "jtvEncoding": "cp1251",
        "loadLogo": true,
        "loadCategoriesAsGenres": true
      }
    }
  ],
  "logosSettings": {
    "installChannelsLogo": true,
    "channelsLogoPreferEpg": true,
    "useChannelsLogoForPrograms": true
  }
}
```

---

## App Settings

App settings cover global preferences related to playback, UI, and catch-up.

### Format Structure

```json
{
  "versionTag": "tvirl.settings.v1",
  "playerSettings": {
    "minBufferMs": 0,
    "minRebufferMs": 0,
    "isUdpxyEnabled": false,
    "udproxyUri": null,
    "scaleMode": "AUTO",
    "autoRestartOnError": "UNSPECIFIED",
    "autoRestartOnStreamEnd": "UNSPECIFIED",
    "experimental": {},
    "expert": {}
  },
  "ui": {
    "volumeNotifications": "IMPORTANT",
    "errorsNotifications": "IMPORTANT"
  },
  "catchup": {
    "autoAddToDvr": true
  }
}
```

### Player Settings

| Field | Type | Description |
|-------|------|-------------|
| `minBufferMs` | Integer | Minimum initial buffer duration in milliseconds. |
| `isUdpxyEnabled` | Boolean | Use udpxy for multicast streams. |
| `udproxyUri` | String | URI of the udpxy server. |
| `scaleMode` | Enum | Video scaling mode. |
| `autoRestartOnError` | Enum | Automatically restart playback if an error occurs. |
| `autoRestartOnStreamEnd` | Enum | Automatically restart playback if stream ends. |

#### `scaleMode` values:
- `AUTO`: System default.
- `FIT`: Fit to screen.
- `FILL`: Fill screen (may distort).
- `ZOOM_AND_CROP`: Zoom and crop to fill screen.

#### `autoRestartOnError` / `autoRestartOnStreamEnd` values:
- `YES`: Enable.
- `NO`: Disable.
- `UNSPECIFIED`: Use system/app default.

### UI Settings

| Field | Type | Description |
|-------|------|-------------|
| `volumeNotifications` | Enum | Mode for volume change notifications. |
| `errorsNotifications` | Enum | Mode for error/warning notifications. |

#### `volumeNotifications` values:
- `HIDE`: Do not show.
- `IMPORTANT`: Show only when volume changed and playback is active.
- `ALWAYS`: Show any changes.

#### `errorsNotifications` values:
- `ALL`: Show all warnings, recovers, and errors.
- `IMPORTANT`: Show only important warnings and errors.
- `ERRORS`: Show only critical errors.

### Catch-up Settings

| Field | Type | Description |
|-------|------|-------------|
| `autoAddToDvr` | Boolean | Automatically add archive programs to system DVR for easier access. |
