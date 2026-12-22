# DiffMyRegistry

A utility application for Windows designed to monitor and analyze changes to the Windows Registry.

DiffMyRegistry helps you identify exactly what has been altered in the registry following the installation of a program, the application of system tweaks, changes to settings, or the execution of specific software.

> **Note:** DiffMyRegistry is **not open source**. This repository does not contain
> the application's source code. It serves only as the official page for the
> application. Downloads and information are provided through the
> [Releases](../../releases) page and the
> [official website](https://www.devatakom.web.id/diffmyregistry/).

## Screenshots

### Main
![Main](/screenshot/screenshot1.PNG)

### Snapshot Creation
![Snapshot Creation](/screenshot/screenshot2.PNG)

### Comparison Results
![Comparison Results](/screenshot/screenshot3.PNG)

## Key Features

### Flexible Snapshot Creation

Capture registry snapshots with three different scopes:

- **Entire registry**: captures the state of all root keys.
- **Specific root keys**: for example, only `HKEY_CURRENT_USER` or `HKEY_LOCAL_MACHINE`.
- **Specific subkeys**: targets only relevant branches, such as
  `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion`, for a faster process and more focused results.

### Comparing Two Snapshots

Compare two snapshots (taken before and after an event) to view changes in detail:

| Change | Description |
|--------|-------------|
| **Added** | New keys or values that have been introduced |
| **Deleted** | Keys or values that have been removed |
| **Modified** | Values whose data has changed, including a comparison between the old and new values |

### Snapshot Explorer

Browse the contents of a snapshot much like you would in the Windows Registry Editor, without affecting the system's actual registry. You can:

- navigate the key structure,
- view values along with their types and data,
- examine the state of the registry as it existed when the snapshot was taken.

### Exporting Comparison Results

Export comparison results into three formats:

- **HTML**: a clean, easy-to-read visual report, ideal for documentation or sharing.
- **TXT**: a simple, lightweight, and universally compatible text report.
- **CSV**: structured data that can be opened in Excel or used for further processing.

## Use Cases

- Analyzing registry changes made by installers or uninstallers
- Locating specific registry entries associated with Windows settings for system tweaking
- Detecting suspicious or unwanted changes to the system
- Documenting configuration changes for system administrators

## Usage

1. Launch DiffMyRegistry (administrator rights are recommended).
2. Create **Snapshot 1** with the scope you need (entire registry, root keys, or subkeys).
3. Perform the action you want to track: install a program, apply a tweak, change a setting, or run software.
4. Create **Snapshot 2** with the same scope.
5. Compare the two snapshots to see added, deleted, and modified entries.
6. Optionally export the results to HTML, TXT, or CSV.

## Requirements

- Windows 7 or newer
- Administrator privileges for accessing protected registry keys

## Download

Get the latest version from the [Releases](../../releases) page, or visit the
[official page](https://www.devatakom.web.id/diffmyregistry/).

## License

DiffMyRegistry is proprietary software and is not open source. The source code is
not available in this repository. See the official page for terms of use and
distribution.

## Feedback & Support

Found a bug or have a suggestion? Please open an
[issue](../../issues) in this repository.

## Donate

If you find this project helpful and would like to support its continued development, consider buying me a coffee or making a donation via Ko-fi or PayPal.

I am currently developing this project on a PC with an **Intel Pentium Dual E2180 @ 2.00 GHz** and **4 GB RAM**, which severely limits resources for building and testing across different platforms. Every contribution goes directly toward upgrading to a new PC so I can develop faster, run proper multi-platform tests, and keep maintaining this project reliably.

<p align="left">
  <a href="[https://ko-fi.com/putudedy]">
    <img src="https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
  <a href="https://paypal.me/DedyAstra">
    <img src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" />
  </a>
</p>

Not able to donate? Giving this repo a ⭐ star, reporting bugs, sharing feedback, or contributing code helps just as much. Thank you for your support!

## Disclaimer

Modifying the registry can cause system instability. DiffMyRegistry is intended for monitoring and analysis; always back up your registry before making any changes based on its results.

---

Developed by [Devata Komputer](https://www.devatakom.web.id/)
