![Rewardium](assets/banner.png)

<p align="center">
  <strong>English</strong> · <a href="README.pt-BR.md" lang="pt-BR">Português (Brasil)</a>
</p>

<p align="center">
  Track today’s Microsoft Rewards points and see how close you are to your next reward.
</p>

<p align="center">
  <a href="https://github.com/Daviihh/Rewardium/releases/download/v4.9.0/Rewardium-Setup.exe"><img src="assets/download-en.svg" width="272" alt="Download Rewardium for Windows"></a><br>
  Windows 10 &amp; 11 · x64 · 67.3 MiB<br>
  <a href="https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0">4.9.0 release notes and SHA-256</a> · <a href="https://github.com/Daviihh/Rewardium/releases">All releases</a>
</p>

**New in 4.9.0** · In **Settings → Schedule**, choose when Autopilot checks progress and whether to play a sound when all selected accounts finish. [Review the installer security notes](https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0) before installing.

![Goals in Rewardium. Nico earned 148 points today and has 8,420 of 10,000 points toward a sample goal.](assets/goals-en.png)

## How far away is your next reward?

In this example, Nico earned **148 points today**. Those points are already part of the **8,420** balance. That leaves **1,580 points** to reach the 10,000-point goal.

- **Today** shows what you earned and which activities still need attention.
- **Goals** lets you name a reward, set a target and follow the fox along the progress bar.
- **Activity** shows which routines finished and where a session stopped.

## Get started on Windows

You’ll need Microsoft Edge and WebView2. Python is included. Setup downloads Chromium if it’s missing.

1. **Check the installer.** Windows may show “Unknown publisher” because the installer has no Authenticode signature. Compare its SHA-256 with the [published value](https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0) before opening it.
2. **Run `Rewardium-Setup.exe`** and choose the installation folder.
3. **Try the guided tour** with a sample account. On a shared PC, check which Edge account Rewardium detected before using the live dashboard.

> **Before using automation**
>
> Rewardium includes automated routines. [Microsoft’s terms](https://www.microsoft.com/en-us/servicesagreement) allow one Rewards account per person and exclude automated searches from qualifying activity. Violations can put your account and points at risk.

<details>
<summary><strong>How do I check the installer in PowerShell?</strong></summary>

Open PowerShell in the download folder and run this command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Rewardium-Setup.exe
```

Compare the full hash with the one listed for the same release. If they differ, don’t run the installer.

</details>

<details>
<summary><strong>How do I update an existing installation?</strong></summary>

**4.3.1 or later** — Accept the in-app prompt or go to **Settings → Updates and backups**. Wait for running tasks to finish before restarting. Rewardium verifies updates with its own public key.

**4.3.0 or earlier in the 4.x series** — Finish running tasks and quit from the Windows system tray. Run setup once and select the folder containing `RewardsCommand.exe`. Check that the button says **Update**. A new folder creates a separate installation.

</details>

<details>
<summary><strong>Can I change the language or mute the scenery?</strong></summary>

Choose English, Brazilian Portuguese, Spanish, French, German or Italian on the welcome screen or in **Settings → General**. Setup and the tray menu follow Windows. Some technical messages remain in Portuguese.

Click the speaker next to Search to mute or restore ambient sounds. Alerts and mascot sounds keep their own volume levels.

</details>

## Report a problem

[Open an issue](https://github.com/Daviihh/Rewardium/issues) with your Rewardium version, Windows version and steps to reproduce the problem. Hide personal details in screenshots. Never upload account files, browser profiles, cookies or logs.

Rewardium is an independent, closed-source project. It has no affiliation with or endorsement from Microsoft.
