# Security & Binary Verification

## Official Download Channels

Only download **Laminar Speed** binaries from official Laminar Labs distribution channels:
- **GitHub Releases:** `https://github.com/Yozang/laminar-speed/releases`
- **Official Studio Website:** `https://laminarfx.com/speed.html`

## Verifying Installer Integrity (SHA-256)

Before running the installer on Windows, you can verify its SHA-256 hash using PowerShell:

```powershell
Get-FileHash .\Laminar_Speed_v4.4_Setup.exe -Algorithm SHA256
```

**Expected SHA-256 for `Laminar_Speed_v4.4_Setup.exe` (`13,485,617 bytes`):**
```text
22888E4B055EA252D7FC857A98D29CE66B55CBF7BE49AFAE2D3F40EADCAED0A0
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
