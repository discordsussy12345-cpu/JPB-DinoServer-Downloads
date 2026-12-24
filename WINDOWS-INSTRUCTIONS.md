# DinoServer â€” Windows instructions

This guide is for running the server on a **Windows computer** and playing JPB on an Android phone or emulator. The Windows download includes the Python runtime; you do not install Python or Termux for this package. Cache files and the game are separate downloads.

**Current public Windows release (1.20.10)** Â· [Latest DinoServer for Windows](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/latest). The public build uses local Guest saves and has no Facebook/Park ID sign-in, cloud saves or ads. GitHub updates and cache downloads are available. The DinoServer Mobile APK has its own release feed.

The 90% offers for Tyrannosaurus, Hybodus and Kaprosuchus refresh at 00:00 UTC each day from December 24 through 26. They end on December 27 at 00:00 UTC. Reopen JPB after the update. You can keep your existing game APK and cache.

**Installation video:** [Watch the supplied installation video, starting at 1:18](https://www.youtube.com/watch?v=RTyVlTEICQQ&t=78s). Use the written steps below for the current release. The video shows an older layout.

## 1. How to install DinoServer on Windows

**If DinoServer crashes with PIL _imaging on 1.20.7 or 1.20.8**, close DinoServer and [download the startup repair ZIP](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/download/windows-startup-repair-1209/DinoServer-Windows-Startup-Repair.zip). Extract directly into the folder containing DinoServer.exe and the server folder. Replace matching files, then open DinoServer to finish updating. Keep your saves and cache.

### 1.1 Choose the correct download

1. Open [Latest Windows release](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/latest).
2. Expand **Assets** if the files are hidden.
3. [Download the full Windows 1.20.10 ZIP](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/download/v1.20.10/DinoServer-Windows-v1.20.10-FULL-FRESH-INSTALL.zip) for a fresh installation.
4. Choose the full Windows package from **Assets**. The launcher handles the **DinoServer-Update** ZIP and its checksum. GitHubâ€™s generated **Source code** archives are for developers.
5. Wait until the download finishes. A browser file ending in `.crdownload` or `.part` is incomplete.
6. Allow several GB of free disk space for the cache download, extracted cache, and backups. You need internet for downloading these files; local play still needs a working connection between the game device and server computer.

### 1.2 Extract the whole application

1. If replacing an older server, close JPB, press **Stop server** in the old launcher, and close the launcher. Closing its window alone does not stop a running server. Keep the old folder intact until your saves work in the new one.
2. In File Explorer, open **Downloads** and find the completed Windows ZIP.
3. Right-click it and choose **Extract Allâ€¦**. Choose a writable folder such as `C:\Games\JPB` or `D:\JPB`. Avoid **Program Files** because DinoServer writes cache and save files beside the app. Click **Extract**.
4. Open the extracted **DinoServer** folder. You should see **DinoServer.exe** beside the **server** folder.
5. Run the EXE from that extracted folder. Do not run inside the ZIP, move only the EXE onto your desktop, or merge this download into the old folder.
6. For a desktop shortcut, right-click the EXE and create a shortcut. Move the shortcut, not the EXE.
7. If Windows flags the download, check that it came from the release linked above. Do not disable antivirus globally. An incomplete or quarantined file must be resolved before continuing.
8. Open **DinoServer.exe**. The server should remain stopped until you press **Start server**. Opening Diagnostics or Cache Delivery does not intentionally start it.

**Already have a park?** Back up the old folder first, then follow section 2. The guided importer requires one guest login on the new server to establish its current device/save ID. Do not uninstall JPB or clear its data to install the server update.

### 1.3 Install the Android cache

1. Close the game and leave the server stopped.
2. In DinoServer, open **Cache Delivery**.
3. Click **Download & Install Android Cache**. It downloads from [JPB-Android-Cache](https://github.com/discordsussy12345-cpu/JPB-Android-Cache), checks the archive and individual files, and installs them into `DinoServer\server\cache_android`.
4. Keep the application open and the computer awake. Downloading is only the first stage; wait for verification and installation to finish too.
5. Use **Download & Install Android Cache** again to resume an interrupted download. The game APK below needs **cache-v2-native-popups**. For cache errors, see section 1.6.
6. If you already downloaded the cache ZIP, use the manual ZIP option on this page and select that archive. Do not select the Windows application ZIP.
7. If copying an already extracted cache manually, put the actual cache files directly inside `server\cache_android`. Avoid `cache_android\cache_android\...` and extra ZIP wrapper folders. The ZIP import is easier because it validates the files.
8. Return to **Overview** and select **Android / Emulator**. The Android cache is downloaded separately. iOS uses its own assets and setup.

### 1.4 Set the computer address and connect the game

1. Connect the computer and phone/emulator to the same trusted local network. A guest Wi-Fi network may block communication between devices.
2. On **Overview**, note the **Computer IP**. It normally resembles `192.168.1.21`; that is an example, not an address everyone should use.
3. If needed, open **Settings**, enable **Detect IP automatically**, or enter your computer's current LAN IPv4 address under **IP address**. Leave **Manifest port** at **9943**, then click **Save settings**.
4. Use **Open LAN ports** in Settings if Windows Firewall blocks the device. Approve the Windows administrator prompt for this operation. Keep Windows Firewall enabled. DinoServer uses TCP **80**, **9943**, and **9933** for the normal Android connection.
5. On the Android device/emulator, open your installed **JPB HOSTS EDITOR**. Enter the **computer's LAN IP** and enable its VPN routing. Accept Android's VPN connection prompt if requested. Only one Android VPN can normally be active at a time.
6. Install the separate [JPB Windows cache-v2 game APK](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/download/v1.20.0/JPB-1.20.0-Beta-WINDOWS-CACHE-V2.apk) (build 270). The DinoServer Mobile localhost game build expects a server inside Android. Keep your existing JPB app data when updating the game APK.
7. **Do not enter `127.0.0.1` when the server runs on Windows.** Inside a phone or emulator it means that Android device itself. It is appropriate only when the server also runs inside that same Android environment.
8. If using another hosts tool instead, follow the launcher's Android connection guide. Its game hosts are `jp-4-9-0-pag.ludia.net` and `jp-4-9-0-pap.ludia.net`. Do not add unrelated CDN redirects from old instructions.
9. Press **Start server** in Overview. Wait for the status to become **Online**. If it reports an error, read it before launching the game.
10. In the phone/emulator browser, open `http://COMPUTER-IP:9943/status/2.0/`, replacing `COMPUTER-IP` with the address from Overview. Example: `http://192.168.1.21:9943/status/2.0/`. A JSON/text status response proves basic reachability. It does not, by itself, prove the game's routing or save identity is correct.
11. Open JPB and choose **Play as Guest**. Leave DinoServer running and the computer awake while you play. Initial game asset downloads can take longer than later logins.

### 1.5 Everyday use, stopping, and updates

- To play again: open DinoServer, check Android / Emulator and the IP, press **Start server**, enable the Android routing app, then open JPB.
- To stop: allow the game to finish saving, close JPB, then press **Stop server**. Keep **Restart** for an intentional restart; do not use it while a save or cache import is underway.
- If your computer's IP changes, update the Android routing app and DinoServer's IP setting. Restart the server so its cache manifest uses the current address.
- For an in-place update, back up the DinoServer folder, close JPB and stop the server. Open DinoServer to check for and install available updates at startup. If you are on a release older than **1.20.3**, use **Check for updates** in the launcher once. The launcher checks the [Windows update feed](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/latest).
- The updater preserves local Guest saves, device links, settings and installed cache. **1.20.2 fixes a fresh Guest login disconnect** and works with the existing cache-v2 APK. You can keep a working cache.
- If an old **Shareable Test** installation has updates disabled, see the one-file updater repair on the [1.20.0 release](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Updates/releases/tag/v1.20.0). If your build cannot use this feed, install the full package in a new folder and follow section 2.
- If you are migrating from a cloud-enabled build, download your park using that build before moving to this public Guest-only edition.

### 1.6 If something does not work

| What you see | What to check |
|---|---|
| EXE will not open | Extract the complete Windows ZIP; ensure `server` remains beside the EXE. Check for an incomplete download or quarantined file. |
| Cache download fails | Check internet and free space. Keep the PC awake and retry, then wait for verification and installation. |
| Cache checksum mismatch | Close JPB and stop DinoServer. In **Cache Delivery**, select **Clear downloaded cache ZIP**, then **Download & Install Android Cache**. This clears the downloaded archive and resume data. |
| Installed cache is damaged | Close JPB and stop DinoServer. In **Cache Delivery**, choose **Reset installed cache & downloads** if clearing the download and trying again failed. Confirm, then download and verify again. The reset preserves saves and settings. |
| A brand-new Guest park disconnects | Update Windows DinoServer to **1.20.2** or later, then retry **Play as Guest**. If it still fails, use the status check below and keep the latest login log. |
| Status page cannot be reached from Android | Start the server deliberately, verify the LAN IP, same-network access, firewall, and whether another program owns the ports. Use **Diagnostics** and **Logs**. |
| Status works but JPB fails | Check original-domain versus IP-patched APK, the Android routing app, Android / Emulator profile, and server log messages. |
| `[GUEST-RECOVERY]` at login | Follow section 2.4; a changed device ID needs linking to its existing park. |
| `[SAVE-LOCK]` at login | Close all copies of the game using that park, stop duplicate server instances, then stop/start this server normally and retry after the old session expires. Keep the exact log message if it persists. Do not delete a live SQLite database or disable save protection. |
| A new empty park appears | Stop playing immediately. Keep both folders/saves and follow section 2.4. Do not overwrite your original park with the empty one. |

### 1.7 Status page keeps loading: Windows Firewall and LDPlayer

With DinoServer running, open `http://COMPUTER-IP:9943/status/2.0/` in both the Windows browser and the browser inside Android/LDPlayer. Replace COMPUTER-IP with the Windows PC's LAN IP shown in Overview. Use HTTP, not HTTPS. Inside LDPlayer, 127.0.0.1 points to the emulator, not the Windows server.

- **Neither browser gets a response:** check the displayed IP, server startup errors and Diagnostics first.
- **Windows responds but Android/LDPlayer hangs:** check the inbound firewall rule below, then the emulator network path.
- **Android/LDPlayer returns `"status":true` but JPB fails:** basic HTTP access works; check the game hosts entries and TCP 9933 access, then capture a fresh login log. A status response alone does not prove game login works.
- Logs showing only `status ok source=local` are the PC's loopback checks. They do not prove the emulator reached the server.

**Allow DinoServer's inbound TCP ports on the Windows PC:**

1. Press **Win + R**, enter `wf.msc`, then press Enter. Administrator access may be required.
2. Select **Inbound Rules > New Rule > Port**.
3. Select **TCP > Specific local ports** and enter `80,9943,9933`.
4. Select **Allow the connection**.
5. Select the profile matching the active connection. Use **Private** for your trusted home network. A Private-only rule will not apply if Windows classifies that connection as Public; check the active profile in Windows network settings instead of selecting every profile blindly.
6. Name the rule **DinoServer TCP**, then click **Finish**. Keep Windows Firewall enabled.
7. Retry the status URL inside Android/LDPlayer with DinoServer running.

These steps follow [Microsoft's firewall guidance](https://support.microsoft.com/en-us/windows/security/firewall/risks-of-allowing-apps-through-windows-firewall). They add a local inbound rule; router port forwarding is not needed for a same-PC emulator or same-home-network setup.

**LDPlayer still cannot reach it, but the Windows browser can:**

Try **LDPlayer Settings > Network > Network Bridging**. Enable it, install the bridge driver if prompted, select the PC's active Wi-Fi/Ethernet adapter and choose **DHCP**. Save and restart LDPlayer, then retry the status URL. Keep the game hosts entries pointing to the **Windows PC's IP**, not the emulator's new IP. Do not assign the emulator the same IP as the PC. See [LDPlayer's official bridge guide](https://www.ldplayer.net/support/how-to-set-up-network-bridging-on-the-android-emulator-ldplayer.html). Bridging is a troubleshooting option, not a guaranteed fix for every timeout.

### 1.8 Add Indominus to the surface offer rotation

The [manual rotation configuration](offer_rotation.json) was published for Windows **1.1.19**. Keep the rotation configuration supplied with your current release.

### Using the original iOS cache

In Windows DinoServer 1.20.7 or later, choose **iOS** and select **JPB-iOS-Cache.zip** for manual cache installation. If you have an IPA and cache bundle, extract the outer ZIP first and leave the inner cache ZIP intact. If v1 is already installed, restart DinoServer after updating. The original Aquatic and Glacier HUD files are supported.

## 2. Import an old guest save

> **MUST PLAY GAME ONCE FIRST TO GET DEVICE/SAVE ID.**

Open **Guest Saves** in the left sidebar, directly below **Cache Delivery**. It contains **Import old guest save**, **Restore existing park / changed device ID**, and **Repair guest save**. Settings > Project files also has an Open Guest Saves shortcut.

### 2.1 Back up your old park

1. Allow the game to finish saving, close JPB, stop the old server and close its launcher.
2. Copy the entire old server folder to a separate dated backup. Keep your original folder intact.
3. Set up the newly extracted server, cache and connection using section 1. Keep the new EXE and server scripts supplied with this release.

A guest save is normally a D-â€¦.json file in the old guest_saves folder. Older layouts may keep that folder at the installation root; the compact layout uses server/guest_saves. Cache files and the game APK do not contain your server park.

**Already updated in place and your existing park loads correctly?** You do not need to import it again. The updater preserves your saves and configuration. Import is for bringing progress from another folder or save file.

### 2.2 Play once on the new server

1. Start the new server and connect JPB to it.
2. Choose **Play as Guest** and actually enter the park. This allows the server to create and record the current device/save identity; simply opening the launcher is not enough.
3. Let it save, close JPB completely, and press **Stop server**.
4. Open **Guest Saves > Import old guest save**. Your current save should appear. If it does not, check the connection and complete the first guest login, then click **Refresh current saves**.

If login is waiting for device approval, see section 2.4. Keep the existing game installation and its app data.

### 2.3 Select and import your old park

1. Click **Select old folder** and select the old release folder (for example 1.0.18), or its **guest_saves** folder. Alternatively, click **Select guest save file** and choose the old JSON directly.
2. If several old parks are found, choose the correct one using its name, level and filename. The importer does not guess between multiple parks.
3. Review **CURRENT DEVICE / SAVE TO RESTORE**. If multiple current saves exist, select the device/save you just played. Importing replaces this selected park's progress.
4. Click **Import old guest save**. Review the old park, destination and device IDs in the confirmation, then confirm.
5. Wait for the success message. Start the server yourself, fully reopen JPB, and choose **Play as Guest**.

The imported copy automatically takes the selected current save's filename. **Leave your old filename and the new server's device/recovery/lock databases intact.** The current device binding remains in place. The original old file is unchanged, and copies of the replaced save and imported data are stored in **server/save_backups/imports**.

The selected old save supplies the progress, wallet and claim history, including aquatic/glacier data actually present in it. The importer cannot reconstruct missing data and does not combine unrelated parks. A live save lock blocks import instead of being forcibly cleared.

### 2.4 If the device is awaiting approval

Open **Guest Saves > Restore existing park / changed device ID** after trying guest login once.

- **The correct old park is already in this server:** select the current device and that existing park, then use **Restore selected park**. Retry guest login. No import or new park is needed.
- **You are deliberately importing a park from another folder:** select the waiting device and approve **Create new park instead**, enter that new park once, close JPB and stop the server, then use the guided import in sections 2.2â€“2.3. The selected new park is the destination that will be replaced.

Check whose device request you are approving on a multi-player server. Keep session databases and ownership protections intact. If the save is still in use, close other copies of the game and stop duplicate server instances before retrying.

### 2.5 Verify the imported park

1. Check the expected level, Bucks, resources, dinosaurs and buildings.
2. Visit each previously unlocked park: Surface, Aquatic and Glacier.
3. Make a small normal change, allow it to save, close JPB and reconnect. Confirm the change persists.
4. Keep the old folder and backups. If the wrong park was selected or progress is missing, stop and retain both copies before attempting recovery.
