# Naa Phone

**[English](#english)** | **[Romana](#romana)**

## English

<details open>
<summary><strong>Requirements & Installation</strong></summary>

### Contents

- [Dependencies](#dependencies)
  - [Install MoonLoader](#1-install-moonloader)
  - [Install mimgui](#2-install-mimgui)
- [First installation](#first-installation)
- [Automatically created files](#automatically-created-files)
- [Upgrade an older version without the updater](#upgrading-an-older-installation-without-the-in-game-updater)
- [Update using the in-game updater](#updating-an-installation-that-already-has-the-updater)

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

### First installation

**The steps below are for your first installation, or if you no longer have the mod's resources folder.**

1. Install the dependencies listed above.
2. Download the **complete Naa Phone ZIP archive attached to release v1.5.0**: [naa_phone v1.5.0](https://github.com/naa-mods/naa_phone/releases/tag/v1.5.0). Choose the ZIP under **Assets**, not GitHub's automatically generated source-code archives. (or click here: [naa_phone.v1.5.0.zip](https://github.com/naa-mods/naa_phone/releases/download/v1.5.0/naa_phone.v1.5.0.zip))
3. Extract the archive.
4. Copy **`naa_phone.lua`** and the **`naa_phone`** folder into your game's **`moonloader`** directory.
5. Start the game and connect to a SA-MP server.
6. Press **X** or type **`/phone`** to open the phone.
7. Open the **Updates** app and click **Check for updates**.
8. Read the changes, click **Install update**, and confirm to install the latest available version. The mod will reload automatically after a successful installation.

> Copy both the script and its resources folder. The standalone `naa_phone.lua` release asset does not contain the font or skin preview images.

### Automatically created files
The settings file is created automatically at:

```text
moonloader/config/naa_phone/settings.ini
```

The updater's cache folder is created automatically when needed at:

```text
moonloader/naa_phone/cache/updates/
```

### Upgrading an older installation without the in-game updater

**If you already have an older version installed from before GitHub releases and the in-game updater were introduced, you only need to replace the script.**

1. Close the game.
2. Open [Releases](https://github.com/naa-mods/naa_phone/releases) and select the newest stable release.
3. Download the standalone **`naa_phone.lua`** file from **Assets**.
4. Replace your existing **`moonloader/naa_phone.lua`** with the downloaded file.
5. Keep your existing **`naa_phone`** resources folder and **`moonloader/config/naa_phone/settings.ini`** to preserve your preferences.
6. Start the game. Future script updates can be installed from the phone's **Updates** app.

You do not need to install the complete v1.5.0 archive again. If resources are missing, follow the first-installation steps above. Check the latest release notes for any additional resource requirements.

### Updating an installation that already has the updater

Open the phone's **Updates** app, click **Check for updates**, and confirm installation if a newer version is available.

Alternatively, close the game and replace only `moonloader/naa_phone.lua` with the standalone script from the newest stable release. If that release requires new resources, follow its manual installation instructions instead.

Keep your existing configuration, and do not leave multiple active `.lua` copies of Naa Phone in the MoonLoader directory.

</details>

## Romana

<details open>
<summary><strong>Cerinte si instructiuni de instalare</strong></summary>

### Cuprins

- [Dependente](#dependente)
  - [Instalarea MoonLoader](#instalarea-moonloader)
  - [Instalarea mimgui](#instalarea-mimgui)
- [Prima instalare](#prima-instalare)
- [Fisiere create automat](#fisiere-create-automat)
- [Actualizarea unei instalari vechi fara updater](#actualizarea-unei-instalari-vechi-fara-updater-in-joc)
- [Actualizarea din joc](#actualizarea-unei-instalari-care-are-deja-updater)

### Dependente

- **GTA San Andreas pentru PC** (recomandat **1.0 US, 32-bit**)
- **SA-MP**
- **MoonLoader 0.26 sau o versiune compatibila mai noua**
- **ASI Loader**
- **SAMP.Lua** (`samp.events`)
- **mimgui**

### Instalarea MoonLoader

Descarca MoonLoader din topicul oficial:

**https://www.blast.hk/threads/13305/**

Recomandam installer-ul **`setup-moonloader.exe`**.
<img width="1003" height="182" alt="Descarcarea installer-ului MoonLoader" src="https://github.com/user-attachments/assets/4b40c4d9-b14e-4f5f-9cf6-c127848034c2" />

1. Ruleaza `setup-moonloader.exe`.
2. La selectarea componentelor, bifeaza:
   - **ASI Loader**
   - **Useful Scripts**
   - **Modules**
3. Continua la alegerea locatiei de instalare si selecteaza **folderul principal GTA San Andreas**.
4. Finalizeaza instalarea.

**SAMP.Lua este inclus prin componenta Modules**, deci nu necesita instalare separata daca folosesti aceasta configuratie.

### Instalarea mimgui

Descarca **`mimgui-v1.7.1.zip`** din sectiunea Assets a release-ului:

**https://github.com/THE-FYP/mimgui/releases**
<img width="1452" height="211" alt="Arhiva mimgui v1.7.1 din release" src="https://github.com/user-attachments/assets/05275046-a733-47ff-9e84-64d6850c2ea3" />

1. Extrage `mimgui-v1.7.1.zip`.
2. Copiaza folderul **`mimgui`** din arhiva in:

```text
GTA San Andreas/moonloader/lib/
```

Calea rezultata trebuie sa fie:

```text
GTA San Andreas/moonloader/lib/mimgui/
```

Pastreaza toate fisierele bibliotecii. Nu crea un folder dublu `mimgui/mimgui` si nu descarca arhivele de cod sursa generate automat de GitHub in locul arhivei din release.

### Instalarea Naa Phone

### Prima instalare

**Urmeaza acesti pasi daca nu ai mai instalat Naa Phone sau nu mai ai folderul cu resursele modului.**

1. Instaleaza dependentele de mai sus.
2. Descarca **arhiva ZIP completa a modului** din [release-ul v1.5.0](https://github.com/naa-mods/naa_phone/releases/tag/v1.5.0). Alege arhiva modului din **Assets**, nu arhivele de cod sursa generate automat de GitHub. (sau foloseste linkul direct: [naa_phone.v1.5.0.zip](https://github.com/naa-mods/naa_phone/releases/download/v1.5.0/naa_phone.v1.5.0.zip))
3. Extrage arhiva.
4. Copiaza **`naa_phone.lua`** si folderul **`naa_phone`** in folderul **`moonloader`** al jocului.
5. Porneste jocul si conecteaza-te la un server SA-MP.
6. Apasa **X** sau foloseste **`/phone`** pentru a deschide telefonul.
7. Deschide **Updates / Actualizari**, apasa **Check for updates / Verifica actualizarile**.
8. Citeste modificarile, apasa pe **Instaleaza actualizarea** si confirma instalarea celei mai recente versiuni disponibile. Modul se va reincarca automat dupa finalizarea cu succes a instalarii.

> Copiaza atat scriptul, cat si folderul cu resursele aferente. Fisierul `naa_phone.lua` (oferit ca element de sine statator) nu contine fontul sau imaginile de previzualizare a skin-urilor.

### Fisiere create automat
Fisierul de setari este creat automat la:

```text
moonloader/config/naa_phone/settings.ini
```

Folderul cache al programului de actualizare este creat automat, atunci cand este necesar, la:

```text
moonloader/naa_phone/cache/updates/
```

### Actualizarea unei instalari vechi fara updater in joc

**Daca ai deja instalata o versiune mai veche, de dinainte de introducerea lansarilor pe GitHub si a sistemului de actualizare din joc, trebuie doar sa inlocuiesti scriptul.**

1. Inchide jocul.
2. Deschide [Releases](https://github.com/naa-mods/naa_phone/releases) si selecteaza cea mai noua versiune stabila.
3. Din **Assets**, descarca doar **`naa_phone.lua`**.
4. Inlocuieste fisierul existent **`moonloader/naa_phone.lua`** cu cel descarcat.
5. Pastreaza folderul existent **`naa_phone`** cu resursele si fisierul **`moonloader/config/naa_phone/settings.ini`**.
6. Porneste jocul. Urmatoarele actualizari ale scriptului pot fi instalate din aplicatia **Updates / Actualizari** a telefonului.

Nu este necesara reinstalarea arhivei complete v1.5.0 daca ai deja toate resursele necesare. Daca instalarea veche nu le contine, urmeaza pasii pentru prima instalare. Verifica intotdeauna descrierea noului release pentru eventuale resurse suplimentare.

### Actualizarea unei instalari care are deja updater

Deschide aplicatia **Updates / Actualizari**, apasa **Check for updates / Verifica actualizarile** si confirma instalarea daca exista o actualizare.

Alternativ, inchide jocul si inlocuieste doar `moonloader/naa_phone.lua` cu scriptul separat din cel mai nou release, exceptand cazul in care descrierea release-ului cere resurse noi.

Pastreaza configuratia existenta si nu lasa mai multe copii active de tip `.lua` ale Naa Phone in directorul MoonLoader.

</details>
