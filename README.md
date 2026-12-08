[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# INCOGNITO MANAGEMENT

**Manage Google Chrome's Incognito Mode using Windows Registry settings and Batch scripts.**

INCOGNITO MANAGEMENT is a Windows utility designed to control the availability of Google Chrome's Incognito Mode.

It provides three configuration options:

- Enable Incognito Mode.
- Disable Incognito Mode.
- Force Incognito Mode.

The project includes a Windows Batch script, Registry files and command-line instructions.

## Features

- Enable or disable Incognito Mode.
- Force Chrome to open in Incognito Mode.
- Manage Chrome policies through the Windows Registry.
- Automatically create backups of the Chrome Registry key.
- Remove conflicting or obsolete Registry values.
- Restart Google Chrome after applying the selected configuration.
- Provide alternative configuration methods using `.REG` files and Command Prompt commands.

## Requirements

- Microsoft Windows.
- Google Chrome installed.
- Administrator privileges.
- Windows Registry access.

## How Incognito Mode is controlled

Google Chrome uses the following Registry key:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome
```

The recommended policy value is:

```text
IncognitoModeAvailability
```

This is a DWORD (32-bit) value with three possible configurations:

| DWORD value | Behaviour |
|---:|---|
| `0` | Incognito Mode enabled |
| `1` | Incognito Mode disabled |
| `2` | Incognito Mode forced |

### Alternative Registry value

The article also describes the older `IncognitoEnabled` value:

| Registry value | Data | Behaviour |
|---|---:|---|
| `IncognitoEnabled` | `0` | Disabled |
| `IncognitoEnabled` | `1` | Enabled |

`IncognitoEnabled` is deprecated. Use `IncognitoModeAvailability` for current configurations.

**Important:** Do not configure both Registry values simultaneously, as they can produce conflicting results.

## Command Prompt commands

The configuration can be changed directly from an elevated Command Prompt.

### Enable Incognito Mode

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 0 /f
```

### Disable Incognito Mode

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 1 /f
```

### Force Incognito Mode

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 2 /f
```

Restart Google Chrome to apply the changes.

## Batch script

The project includes a Batch script called:

```text
IncognitoModeAvailability.bat
```

It provides an interactive interface to select the desired configuration.

### Available options

| Option | Action |
|---|---|
| `YES` | Enable Incognito Mode |
| `NO` | Disable Incognito Mode |
| `FORCED` | Force Incognito Mode |

Use the `TAB` key to select an option and press `ENTER` to confirm.

### Execution workflow

The Batch script performs the following operations:

1. Checks whether it is running with administrator privileges.
2. Creates the required working directories.
3. Displays the available configuration options.
4. Closes Google Chrome before changing its configuration.
5. Creates a backup of the existing Chrome Registry key, when available.
6. Removes conflicting Incognito Registry values.
7. Applies the selected `IncognitoModeAvailability` configuration.
8. Starts Google Chrome again.
9. Removes temporary working files.

The script stores Registry backups in the `BACKUP` directory, using a timestamp in each filename.

Example:

```text
BACKUP\
    Google Chrome (20250426183305).reg
```

## Registry files

The project also provides alternative `.REG` configurations.

These files allow you to change Incognito Mode settings without running the Batch script.

### Enable Incognito Mode

Filename suggestion: `IncognitoModeAvailability (YES).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000000
```

### Disable Incognito Mode

Filename suggestion: `IncognitoModeAvailability (NO).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000001
```

### Force Incognito Mode

Filename suggestion: `IncognitoModeAvailability (FORCED).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000002
```

To apply a configuration, save the desired content with the `.reg` extension and double-click the resulting file.

## Force Incognito Mode using a shortcut

Google Chrome also supports the `--incognito` command-line parameter.

You can create a Windows shortcut using the following target:

```text
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --incognito
```

This starts Chrome in Incognito Mode without permanently changing the Registry configuration.

This method is useful when you want to open a specific Chrome shortcut in Incognito Mode.

## Enabling extensions in Incognito Mode

Chrome extensions are disabled by default in Incognito Mode.

To enable an extension:

1. Open Google Chrome.
2. Navigate to **Extensions → Manage Extensions**.
3. Find the extension you want to use.
4. Open its details.
5. Enable **Allow in Incognito**.

Repeat this procedure for each extension you want to make available.

## Project download

Download the latest release directly from GitHub:

[Download INCOGNITO MANAGEMENT](https://github.com/USERNAME/REPOSITORY/releases/latest)

## Version information

| Property | Value |
|---|---|
| Project | INCOGNITO MANAGEMENT |
| Version | 1.0 |
| Language | English |
| Platform | Microsoft Windows |
| License | CC BY-NC-SA 4.0 |
| Original archive size | 7,034 bytes |
| Original archive MD5 | `06fc4df48d54790bd8b4ebff02b0e990` |

## Original article

[Come gestire la navigazione in incognito di Google Chrome — Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/2025/04/27/come-gestire-la-navigazione-in-incognito-di-google-chrome/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
