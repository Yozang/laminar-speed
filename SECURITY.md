# Security & Binary Verification

## Official Download Channels

Only download **Laminar Speed** binaries from official Laminar Labs distribution channels:
- **GitHub Releases:** `https://github.com/Yozang/laminar-speed/releases`
- **Official Studio Website:** `https://laminarfx.com/speed`

## Verifying Installer Integrity (SHA-256)

Before running an installer, you can verify its cryptographic SHA-256 hash:

### Windows (PowerShell)
```powershell
Get-FileHash .\Laminar_Speed_v4.7.2_Setup.exe -Algorithm SHA256
```

**Expected SHA-256 for `Laminar_Speed_v4.7.2_Setup.exe` (`14,656,024 bytes` / `13.98 MB`):**
```text
0130123B7309FA3607D629D6A736CF64A23860CD787DC505CF8EB3DF9738D8EB
```

### macOS (Terminal)
```bash
shasum -a 256 Laminar_Speed_v4.7.2_macOS_Universal.dmg
```

**Expected SHA-256 for `Laminar_Speed_v4.7.2_macOS_Universal.dmg` (`12,984,592 bytes` / `12.38 MB`):**
```text
74C68FA78FBAA14B7B2A47BF5E7BFE3C6B21E1A4842AB7FC9988F6568C32E95D
```

## Windows SmartScreen & macOS Gatekeeper Notes

Independent freeware installers that do not yet carry an EV code-signing certificate or Apple notarization may trigger a standard OS security prompt on first open:

- **Windows SmartScreen:** Verify the SHA-256 hash above (or inspect on [VirusTotal](https://www.virustotal.com/)), then click **More info** → **Run anyway**.
- **macOS Gatekeeper:** Verify the SHA-256 hash above, open the `.dmg`, right-click the `.pkg` installer and choose **Open** — or go to **System Settings → Privacy & Security** and click **Open Anyway**.

## Privacy & Offline Execution

Laminar Speed runs **100% locally** on your GPU inside Adobe After Effects. It does not upload footage, does not require internet access during rendering, and does not install background services or launcher daemons.

## Reporting Security Issues

If you discover a security concern or suspicious mirror redistributing modified binaries, please contact `support@laminarfx.com`.
