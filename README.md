 <p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:Redirect/file/Thunderbird_2023_icon.svg" width="100" alt="Thunderbird logo">
</p>

<h1 align="center">Thunderbird UI</h1>

<p align="center">
  A clean and minimal UI customization for Mozilla Thunderbird on Linux.
</p>

---


# Thunderbird UI

**Thunderbird UI** is a clean and minimal UI customization for Mozilla Thunderbird on Linux. It brings a refined look to your email experience with improved layouts, better readability, and carefully tuned spacing while preserving Thunderbird’s native functionality.

## Features

- Clean and minimal interface
- Improved mail layout and readability
- Refined account and folder sidebar
- Subtle spacing and separators
- Preserves native Thunderbird functionality


## Preview

A closer look at the Thunderbird UI customization.

### Inbox Overview

![Thunderbird UI Inbox Overview](screenshots/inbox-overview.png.png)

## Installation

### Step 1 — Enable custom stylesheets

1. Open Thunderbird.
2. Navigate to **Settings → General → Config Editor**.
3. Search for:

   `toolkit.legacyUserProfileCustomizations.stylesheets`

4. Change its value to `true`.

### Step 2 — Find your Thunderbird profile

1. Open Thunderbird.
2. Navigate to **Help → Troubleshooting Information**.
3. Find **Profile Folder**.
4. Click **Open Folder**.

This opens your active Thunderbird profile directory.

### Step 3 — Locate your profile directory

Common Linux profile locations:

**Flatpak installation**

```text
~/.var/app/org.mozilla.Thunderbird/.thunderbird/
```

**Standard Linux installation (RPM, DEB and other native packages)**

```text
~/.thunderbird/
```

**Note:** Profile locations may vary depending on your installation method and existing Thunderbird configuration. The paths above are common locations, not guaranteed paths. Always use **Help → Troubleshooting Information → Profile Folder → Open Folder** to locate your actual active profile.

Open the active profile folder if you are navigating manually.

### Step 4 — Download the theme

1. Visit this repository.
2. Click **Code**.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted folder.

### Step 5 — Copy the theme files

Copy the `chrome` folder into your active Thunderbird profile directory.

If a `chrome` folder already exists, back it up before merging or replacing its contents.

The final directory structure should look like this:

```text
Thunderbird Profile/
└── chrome/
    ├── userChrome.css
    └── userContent.css
```

### Step 6 — Restart Thunderbird

Close Thunderbird completely and reopen it.

The customization should now be applied.

## Compatibility

- Designed for Linux.
- Tested with Thunderbird Flatpak on Fedora Linux.
- Compatibility with other Linux distributions(other than Fedora) and installation methods has not been fully tested.
- Thunderbird updates may affect custom CSS styling.

## Files

| File | Description |
|---|---|
| `userChrome.css` | Thunderbird application interface styling |
| `userContent.css` | Message content styling |

## License

See the [LICENSE](LICENSE) file.

---

> [!TIP]
> **Enjoying Thunderbird UI?**
>
> If you find this project useful, please consider giving it a ⭐ star on GitHub.
> Your support helps the project gain visibility and encourages further development.
>
> **Thank you for your support!**
