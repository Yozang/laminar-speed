# Security & Binary Verification

## Official Download Channels

Only download **Laminar Speed** binaries from official Laminar Labs distribution channels:
- **GitHub Releases:** `https://github.com/Yozang/laminar-speed/releases`
- **Official Studio Website:** `https://laminarfx.com/speed`

## Verifying Installer Integrity (SHA-256)

Before running the installer on Windows, you can verify its SHA-256 hash using PowerShell:

```powershell
Get-FileHash .\Laminar_Speed_v4.7.1_Setup.exe -Algorithm SHA256
```

**Expected SHA-256 for `Laminar_Speed_v4.7.1_Setup.exe` (`14,653,559 bytes`):**
```text
436644A1A7691680EC62109977DBAB4B55CA2A93434F70A2481E87DDE133E22E
```

## Windows SmartScreen Note

Independent Windows installers that do not yet carry an EV code-signing certificate or high download volume may trigger a standard Microsoft Defender SmartScreen prompt (*"Windows protected your PC"*).

1. Verify the SHA-256 hash above matches your downloaded file.
2. You are also welcome to inspect the installer on [VirusTotal](https://www.virustotal.com/) prior to installation.
3. Click **More info** and choose **Run anyway** if you trust the verified release.

## Privacy & Offline Execution

Laminar Speed runs **100% locally** on your GPU inside Adobe After Effects. It does not upload footage, does not require internet access during rendering, and does not install background services or launcher daemons.

## Reporting Security Issues

If you discover a security concern or suspicious mirror redistributing modified binaries, please contact `support@laminarfx.com`.
