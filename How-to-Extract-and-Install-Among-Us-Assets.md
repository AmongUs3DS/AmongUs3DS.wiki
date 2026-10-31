For legal reasons, this homebrew port does not include the game's art or audio assets. You must own **Among Us** on Steam to play. This guide will show you how to download a clean version of the game files using the Steam Console, extract your legal copy's assets, and send them to your 3DS.

### Prerequisites

* **Among Us** owned on Steam.
* **AssetStudio** (Download the latest release [here](https://github.com/Perfare/AssetStudio/releases).
* A method to transfer files to your 3DS (either **ftpd** homebrew app or taking out your MicroSD card).

### Step 1: Download Game Files via Steam Console

Instead of using your installed game directory, you can pull a specific, clean version directly through Steam using its built-in console.

1. Make sure Steam is running on your PC.
2. Press `Win + R` on your keyboard to open the Windows Run dialog.
3. Type `steam://open/console` and press **Enter**. This will open the **Console** tab inside the Steam desktop app.
4. In the Steam console text box at the bottom, type the following command and press **Enter**:

```text
download_depot 945360 945361 8969023746453332691
```

5. Steam will begin downloading the depot in the background. **Watch the console text for the completion message**, which will output the exact file path where the files were saved (usually located under `Steam\steamapps\content\app_945360\depot_945361`).

### Step 2: Extract the Assets

1. Open **AssetStudioGUI.exe**.
2. Go to **File > Load Folder** and navigate to the directory path provided by the Steam console in Step 1 (specifically targeting the folder containing `Among Us_Data`).
3. Wait a moment for the game files to load, then click the **Asset List** tab.
4. Click the **Filter Type** dropdown and check **ONLY** `Sprite` and `AudioClip`.

<img width="168" height="270" alt="image" src="https://github.com/user-attachments/assets/2375fee2-8f39-4f84-87b6-8a4a36ca906b" />

5. Press `Ctrl + A` to select everything in the list.
6. Right-click any highlighted item and select **Export > Selected assets**.
7. Create a new empty folder on your Desktop called `temp` and extract the files there.

### Step 3: Format the Folders & Files

The 3DS expects specific folder names and cannot read filenames with spaces.

1. Open your `temp` folder. You should see folders named `Sprite` and `AudioClip` (or similar depending on the AssetStudio version).
2. Click the address bar at the top of the File Explorer window, type `powershell`, and press Enter.
3. Copy and paste the following command into the blue window and press Enter:
```powershell
Rename-Item -Path "Sprite*" -NewName "sprites" -ErrorAction SilentlyContinue; Rename-Item -Path "AudioClip*" -NewName "audio" -ErrorAction SilentlyContinue; Get-ChildItem -File -Recurse | Rename-Item -NewName { $_.Name -replace ' ', '_' }

```

4. Close PowerShell. Your folders should now be strictly named `sprites` and `audio`, and every file inside them will have underscores instead of spaces.

### Step 4: Create the ZIP Archive

1. Inside your `temp` folder, highlight both the `sprites` and `audio` folders.
2. Right-click them and select **Send to > Compressed (zipped) folder**.
3. Name the new file **`assets.zip`**.

<img width="625" height="481" alt="image" src="https://github.com/user-attachments/assets/c9bb84e1-da8a-4d37-add2-1e869622fb09" />
<img width="616" height="91" alt="image" src="https://github.com/user-attachments/assets/6830cdf5-82a4-4c7e-bc3a-893b30eb02b2" />

### Step 5: Transfer to your 3DS

You have two options to get `assets.zip` onto your 3DS:

#### Option A: Using MicroSD Card (Fastest)

1. Power off your 3DS and take out your MicroSD card.
2. Plug it into your PC using a card reader.
3. Copy `assets.zip` directly into the folder: `sdmc:/3ds/AmongUs3DS/`. *(If the folders don't exist yet, create them)*.
4. Put the MicroSD card back into your 3DS and launch the game.

#### Option B: Using `ftpd` (Wireless)

1. Launch the **ftpd** homebrew application on your 3DS to start an FTP server and note your 3DS IP address.
2. Open an FTP client on your PC (like **FileZilla**).
3. Connect to your 3DS IP address using port `5000`.
4. Navigate to `/3ds/AmongUs3DS/` and upload your `assets.zip` file there.

Once the file is in place, restart the game on your 3DS and it will automatically extract and install your assets!