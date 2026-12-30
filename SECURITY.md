# Security & Binary Verification

## Official Download Channels

Only download **Laminar Speed** binaries from official Laminar Labs distribution channels:
- **GitHub Releases:** `https://github.com/Yozang/laminar-speed/releases`
- **Official Studio Website:** `https://laminarfx.com/speed`

## Verifying Installer Integrity (SHA-256)

Before running an installer, you can verify its cryptographic SHA-256 hash:

### Windows (PowerShell)
```powershell
Get-FileHash .\Laminar_Speed_v5.0.3_Setup.exe -Algorithm SHA256
```

**Expected SHA-256 for `Laminar_Speed_v5.0.3_Setup.exe` (`24,534,361 bytes` / `23.40 MB`):**
```text
E76C85A8117E6B870E307D27635BF347E97A1B0A8C79980CA0F3A0514F04864C
```

### macOS (Terminal)
```bash
shasum -a 256 Laminar_Speed_v5.0.3_macOS_Universal.dmg
```

**Expected SHA-256 for `Laminar_Speed_v5.0.3_macOS_Universal.dmg` (`14,401,150 bytes` / `13.73 MB`):**
```text
B704C7FADFAEBE0528EDA2DEBF7BF3BC842AF469A8BA73A83D61D978F566C19C
```

## Windows SmartScreen & macOS Gatekeeper Notes

Independent freeware installers that do not yet carry an EV code-signing certificate or Apple notarization may trigger a standard OS security prompt on first open:

- **Windows SmartScreen:** Verify the SHA-256 hash above (or inspect on [VirusTotal](https://www.virustotal.com/)), then click **More info** → **Run anyway**.
- **macOS Gatekeeper:** Verify the SHA-256 hash above, open the `.dmg`, right-click the `.pkg` installer and choose **Open** — or go to **System Settings → Privacy & Security** and click **Open Anyway**.

## Privacy & Offline Execution

Laminar Speed runs **100% locally** on your GPU inside Adobe After Effects. It does not upload footage, does not require internet access during rendering, and does not install background services or launcher daemons. The optional Update indicator only performs a lightweight version check against `api.laminarfx.com/v1/updates` (and can be muted or disabled directly inside the plugin).

## Reporting Security Issues

If you discover a security concern or suspicious mirror redistributing modified binaries, please contact `support@laminarfx.com`.
