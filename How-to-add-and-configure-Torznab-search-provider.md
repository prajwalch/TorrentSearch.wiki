<h1>Overview</h1>

TorrentSearch comes with a few built-in search providers. Although these are often sufficient for
most users, those who wish to perform searches at a wider array of sites have the option of adding
Torznab compatible search provider.

### What is Torznab ?

[Torznab](https://torznab.github.io/spec-1.3-draft/torznab/Specification-v1.3.html) is an API specification which is built around a simple XML/RSS feed with filtering and paging capabilities.

There are several application compatible with this specification. Its goal is to support as many torrent sites as possible, parse the content and convert the results into Torznab format so it can be consumed by other applications such as TorrentSearch.

These are the most popular applications:

- [Jackett](https://github.com/Jackett/Jackett). It supports more than 500 torrent sites and has the biggest user base.
- [Prowlarr](https://github.com/Prowlarr/Prowlarr): It supports the same sites as Jackett but with more modern UI.
- [NZB Hydra](https://github.com/theotherp/nzbhydra2): It includes more features but supports less torrent sites.
- [Cardigann](https://github.com/cardigann/cardigann): Some sites still work, but it is no longer maintained.

## Table of contents

- [Table of contents](#table-of-contents)
- [Jackett](#jackett)
  - [Installation](#installation)
  - [Adding indexers](#adding-indexers)
  - [Testing indexers](#testing-indexers)
  - [Adding to TorrentSearch](#adding-to-torrentsearch)
  - [Troubleshooting](#troubleshooting)
- [Prowlarr installation](#prowlarr-installation)
  - [Adding to TorrentSearch](#adding-to-torrentsearch-1)
  - [Troubleshooting](#troubleshooting-1)

## Jackett

### Installation

[Jackett](https://github.com/Jackett/Jackett) is available for Windows, Linux and macOS. You can find the full installation instructions [here](https://github.com/Jackett/Jackett#installation-on-windows), and binary at the GitHub [release](https://github.com/Jackett/Jackett/releases/latest) page. If you want Jackett to run automatically at system startup, install it as a system service, otherwise you can run it manually from terminal.

Once Jackett is installed and started. Open http://127.0.0.1:9117/ on your browser and you should see the main dashboard.

<img alt="jackett_1" src="https://github.com/user-attachments/assets/f66fcf04-ac7c-411d-ad23-f140a6b383ec" />

### Adding indexers

The next step is to add your favorite torrent sites. Click the `Add Indexer` button - This opens a new dialog with list of indexer. From there, click the `Show all` menu button under the `Type` column and select `Public` to filter only public indexers.

<img alt="jackett_1_1" src="https://github.com/user-attachments/assets/4c01ac82-ca34-44da-ae46-8e78f16f0a97" /><img alt="jackett_2" src="https://github.com/user-attachments/assets/f60013d3-3d01-49b5-9c30-3bd199d83228" />
<img alt="jackett_3" src="https://github.com/user-attachments/assets/b1225c1a-3037-4cb8-94e3-664f203d5d50" />

Select the indexer you want to add, then scroll to the bottom and click the `Add Selected` button. Once added, the dashboard then shows the added indexer/s.

<img alt="jackett_6" src="https://github.com/user-attachments/assets/45179b67-17b5-4feb-b2a2-73a5a3bfeec3" />

If you want to test the indexer before adding it to TorrentSearch, jump to next section, otherwise forward to [Adding to TorrentSearch](#adding-to-torrentsearch) section directly.

### Testing indexers

To test indexers, click `Manual Search`, then either select the specific indexer you want to test or leave as default to test all indexers. Once you confirm its working, jump to next section for adding it to TorrentSearch.

<img alt="jackett_5" src="https://github.com/user-attachments/assets/8c368288-7156-4721-8449-bab52b366ecd" />
<img alt="jackett_5_1" src="https://github.com/user-attachments/assets/2d71b257-7e95-465f-8c2b-5fa11e9a2150" />

### Adding to TorrentSearch

From here on, we will use the mobile browser to access the dashboard, that way we can easily copy and paste API key and URL to TorrentSearch. To access it, first find your PC IP address, and open `http://<YOUR PC IP ADDRESS>:9117` on your browser. If you cannot access the page, ensure `External access` is checked on Jackett and most importantly, firewall on your PC is properly configured to allow incoming connection on port 9117.

> [!IMPORTANT]
> If you have changed the Jackett port, make sure you use the correct one.

<img alt="Screenshot_2026-05-29-15-17-04-989_com android chrome" src="https://github.com/user-attachments/assets/9601b200-7bdd-4671-ad70-73c173988bd6" />
<img alt="Screenshot_2026-05-28-14-57-58-058_com android chrome" src="https://github.com/user-attachments/assets/6a1b3888-511d-4aa3-a958-aaab91ed2cbe" />

Now, copy and paste API key and URL to TorrentSearch and give the name you want to have. Don't worry about the category, just leave it to `All`. You can check the connection by clicking the `Check connection` button but sometimes due to an unknown issue it may show "Unexpected error" message, but you can save it regardless. Once the config is saved, turn the provider on and try searching it.

> [!IMPORTANT]
> 
> If you're copying the API URL from PC, make sure to replace the `localhost` or `[::1]` from URL
> with your PC IP address, after pasting.
>
> For example: 
> 
> When you click the `Copy Torznab Feed` you will get something like this:
>
> `http://[::1]:9117/api/v2.0/indexers/linuxtracker/results/torznab/`
>                              or
> `http://localhost:9117/api/v2.0/indexers/linuxtracker/results/torznab/`
> 
> Replace it with:
>
> `http://<PC IP address>:9117/api/v2.0/indexers/linuxtracker/results/torznab/`

<img alt="adding_to_torrentsearch" src="https://github.com/user-attachments/assets/23c55b02-af60-44f2-b1e7-e1294c152999" />
<img alt="jackett_final" src="https://github.com/user-attachments/assets/32818261-21e8-4a75-b029-82509a93cf3c" />

### Troubleshooting 

If the search doesn't return any results, check errors via `: > View errors` on TorrentSearch.
If the action is disabled and nothing to see, make sure the category is set to `All` during configuration.

<img alt="jackett_error_on_torrentsearch" src="https://github.com/user-attachments/assets/448a5bd4-8ce5-4395-901c-c8d6ffe91871" />

If the errors are about connection related, check Jackett is running on your PC. If it is running, check the Jackett logs in your terminal (when running manually) or through its Web UI (when installed as a service) for any error messages. As I said in the [Adding to TorrenSearch](#adding-to-torrentsearch) section, firewall on your PC should be properly configured to allow incoming connection from your mobile device to PC on Jackett port (default to 9117). If you're sure everything is correctly configured, export the TorrentSearch logs from Settings screen, if shown, take a screenshot of errors, then open an [issue](https://github.com/prajwalch/TorrentSearch/issues) by attaching `torrentsearch_logs.txt` and screenshot file.

<div align="center">
<img alt="Screenshot_20250902_153815" src="https://github.com/user-attachments/assets/c07286e4-5963-4853-a036-b4e25b515c40" />

Scroll to bottom and click `View logs` button.
<img alt="Screenshot 2025-09-04 at 11-18-28 Jackett" src="https://github.com/user-attachments/assets/bef08dad-7cba-4cf3-8e9f-e167d540e751" />
<img alt="Screenshot 2025-09-02 at 15-39-17 Jackett" src="https://github.com/user-attachments/assets/aadf98cf-20ad-412e-a230-213b39e652c4" />
</div>

## Prowlarr installation

[Prowlarr](https://github.com/Prowlarr/Prowlarr) is available for Windows, Linux. FreeBSD and macOS. You can find the installation instructions [here](https://wiki.servarr.com/en/prowlarr/installation). It's really recommended to install Prowlarr as a system service. In this way it will start automatically when you start the computer and it will always be up to date.

If you want to simply download and run it manually every time, grab the binary from Github [releases](https://github.com/Prowlarr/Prowlarr/releases) page and run it.

Once Prowlarr is installed and started, open http://127.0.0.1:9696/ on your browser. First time, it will ask you to configure password. Set these values:

- `Authentication Method`: `Basic (Browser Popup)`
- `Authentication Required`: `Disabled for Local Addresses`
- `Username`: Anything you like
- `Password`: Anything you like
- `Password Confirmation`: Same as `Password`

<img alt="Prowlarr password configuration dashboard" src="https://github.com/user-attachments/assets/e968c417-9807-492c-a34c-ef8083b3f114" />

Once you configured you should see this:

<img alt="Prowlarr initial dashboard" src="https://github.com/user-attachments/assets/7427ee2d-1721-45d9-a2d8-4f5f689ff244" />

Click `Add New Indexer` and wait for it to load. Set `Protocol` to `torrent` and `Privacy` to `Public`. Then, select the indexer you want to add and click `Save` in the dialog.

<img alt="Prowlarr indexers list" src="https://github.com/user-attachments/assets/2c233712-2fb0-4429-9959-aef1124347cd" />
<img alt="Prowlarr indexer dialog" src="https://github.com/user-attachments/assets/6bb73efa-a7fa-4e34-bcca-c28534792281" />

Once added your dashboard should look like this:

<img alt="Prowlarr dashboard with indexer added" src="https://github.com/user-attachments/assets/6e84ca51-4b2a-4753-9239-b394683ec711" />

Before adding it to TorrentSearch test whether the indexer is working or not.

<img alt="Prowlarr search page link" src="https://github.com/user-attachments/assets/911c38d1-6865-451e-86fb-f41f4b538dad" />
<img alt="Prowlarr search results for 'ubuntu'" src="https://github.com/user-attachments/assets/14bd398d-b2bf-4292-9a9c-b4f4df10e3d4" />

### Adding to TorrentSearch

Go to `Settings > Search providers` and then click `+` button.

<div align="center">
<img src="https://github.com/user-attachments/assets/f7c34b39-5ac4-4f0c-b2a1-06f87d22d6ec" width="30%" />
<img src="https://github.com/user-attachments/assets/a4447ee3-a0ff-4257-9660-cbe340eca4e0" width="30%" />
<img src="https://github.com/user-attachments/assets/a6ab8a03-ad84-4c37-b5ee-6002129a5888" width="30%" />
</div>

You will see a `Add search provider` screen. Now, on your PC you have to copy indexer URL and the API key from the Prowlarr Web UI. Click the name of the indexer then copy `Torznab Url` from the dialog.

<img alt="p_8" src="https://github.com/user-attachments/assets/8f73868b-bc39-4c91-b206-4e20d283aec5" />
<img alt="Prowlarr indexer info" src="https://github.com/user-attachments/assets/8e646af2-3366-42a7-b14e-e7f6c552f5e7" />

> [!IMPORTANT]
> 
> Replace `localhost` or `[::1]` with your PC IP address.

To copy API key, go to `Settings` > `General`, then scroll down and you will see your API key. Copy that and paste it into TorrentSearch.

<div align="center">
<img alt="Prowlarr general settings page" src="https://github.com/user-attachments/assets/2fc8f042-1275-4526-9cb8-a578fe0c21f2" />
<img alt="Prowlarr API key" src="https://github.com/user-attachments/assets/f502ba7e-c6bc-4892-87c7-755fdc2caf90" />
<img width="30%" src="https://github.com/user-attachments/assets/6305afa4-9fde-4059-9a3b-c2e465cd3a7c" />
</div>

If the indexer specializes in only one category, you can select it in the `Category` field; otherwise, leave it set to the default (`All`).
The `Safety status` field tells TorrentSearch whether the indexer is safe or not. If you select `Unsafe`, the indexer will be automatically disabled when you turn off `Enable NSFW mode`.

When you're done, enable it and perform a search to see if it works or not.

<div align="center">
<img width="30%" src="https://github.com/user-attachments/assets/cc0075f4-f7e3-478f-9cc2-3b1accb131d4" />
<img width="30%" src="https://github.com/user-attachments/assets/05487364-f7fd-4f1b-a8b2-17ea205f3f97" />
</div>

### Troubleshooting 

If the search doesn’t return any results, first check whether Prowlarr is running on your PC. If it is, check the Prowlarr logs in your terminal (when running manually) or through its Web UI (when installed as a service) for any error messages. If the issue persists, open an [issue](https://github.com/prajwalch/TorrentSearch/issues).

<div align="center">
<img alt="Prowlarr logs in Terminal" src="https://github.com/user-attachments/assets/efd55dcc-ef72-4447-909a-bad8e5022600" />
<img alt="Prowlarr logs in its Web UI" src="https://github.com/user-attachments/assets/abaa0bc6-be05-48ba-bafb-f9701689d441" />
</div>
