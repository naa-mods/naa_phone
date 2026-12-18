# Naa Phone - Requirements & Installation

## Dependencies

- **GTA San Andreas for PC** (version **1.0 US, 32-bit recommended**)
- **SA-MP**
- **MoonLoader 0.26 or a compatible newer version**
- **ASI Loader**
- **SAMP.Lua** (`samp.events`)
- **mimgui**

### 1. Install MoonLoader

Download MoonLoader from its official thread:

**https://www.blast.hk/threads/13305/**

We recommend downloading the installer: **`setup-moonloader.exe`**.
<img width="1003" height="182" alt="image" src="https://github.com/user-attachments/assets/4b40c4d9-b14e-4f5f-9cf6-c127848034c2" />


1. Run `setup-moonloader.exe`.
2. On the component selection screen, check:
   - **ASI Loader**
   - **Useful Scripts**
   - **Modules**
3. Continue to the installation location screen and select your **GTA San Andreas folder**.
4. Complete the installation.

**SAMP.Lua is included with the Modules component**, so a separate SAMP.Lua installation is not needed with this setup.

### 2. Install mimgui

Download **`mimgui-v1.7.1.zip`** from the release assets:

**https://github.com/THE-FYP/mimgui/releases**

<img width="1452" height="211" alt="image" src="https://github.com/user-attachments/assets/05275046-a733-47ff-9e84-64d6850c2ea3" />


1. Extract `mimgui-v1.7.1.zip`.
2. Copy the **`mimgui`** folder from the archive into:

```text
GTA San Andreas/moonloader/lib/
```

The resulting path must be:

```text
GTA San Andreas/moonloader/lib/mimgui/
```

Keep all files inside the library folder. Do not create an extra nested `mimgui/mimgui` directory, and do not download the automatically generated source-code archives instead of the release asset.

## Install Naa Phone

1. Install the dependencies listed above.
2. Download the **complete Naa Phone ZIP archive attached to release v1.5.0**: [naa_phone v1.5.0](https://github.com/naa-mods/naa_phone/releases/tag/v1.5.0). Choose the ZIP under **Assets**, not GitHub's automatically generated source-code archives. (or click here: [naa_phone.v1.5.0.zip](https://github.com/naa-mods/naa_phone/releases/download/v1.5.0/naa_phone.v1.5.0.zip))
3. Extract the archive.
4. Copy **`naa_phone.lua`** and the **`naa_phone`** folder into your game's **`moonloader`** directory.
5. Start the game and connect to a SA-MP server.
6. Press **X** or type **`/phone`** to open the phone.
7. Open the **Updates** app and click **Check for updates**.
8. Read the changes, click **Install update**, and confirm to install the latest available version. The mod will reload automatically after a successful installation.

> Copy both the script and its resources folder. The standalone `naa_phone.lua` release asset does not contain the font or skin preview images.

The settings file is created automatically at:

```text
moonloader/config/naa_phone/settings.ini
```

The updater's cache folder is created automatically when needed at:

```text
moonloader/naa_phone/cache/updates/
```

### Updating an existing installation manually

1. Close the game.
2. Replace `naa_phone.lua` and the resources supplied in the new release.
3. Keep your existing `moonloader/config/naa_phone/settings.ini` to preserve your preferences.
4. Do not leave multiple active `.lua` copies of Naa Phone in the MoonLoader directory.
