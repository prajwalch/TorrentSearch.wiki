TorrentSearch comes with a few built-in search providers. Although these are often sufficient for most users, those who wish to perform searches at a wider array of sites have the option of adding Torznab compatible search provider.

## What is Torznab ?

[Torznab](https://torznab.github.io/spec-1.3-draft/torznab/Specification-v1.3.html) is an API specification which is built around a simple XML/RSS feed with filtering and paging capabilities.

There are several application compatible with this specification. Its goal is to support as many torrent sites as possible, parse the content and convert the results into Torznab format so it can be consumed by other applications such as TorrentSearch.

These are the most popular applications:

- [Jackett](https://github.com/Jackett/Jackett). It supports more than 500 torrent sites and has the biggest user base.
- [Prowlarr](https://github.com/Prowlarr/Prowlarr): It supports the same sites as Jackett but with more modern UI.
- [NZB Hydra](https://github.com/theotherp/nzbhydra2): It includes more features but supports less torrent sites.
- [Cardigann](https://github.com/cardigann/cardigann): Some sites still work, but it is no longer maintained.

## Jackett installation

[Jackett](https://github.com/Jackett/Jackett) is available for Windows, Linux and macOS. You can find the installation instructions [here](https://github.com/Jackett/Jackett#installation-on-windows). It's really recommended to install Jackett as a system service. In this way it will start automatically when you start the computer and it will always be up to date.

Once Jackett is installed and started. Open http://127.0.0.1:9117/ on your browser and you should see this dashboard:

<img alt="jackett_1" src="https://github.com/user-attachments/assets/f66fcf04-ac7c-411d-ad23-f140a6b383ec" />

The next step is to add your favorite torrent sites. Click the `Add Indexer` button. This opens a new dialog with list of indexers.

<img alt="jackett_1_1" src="https://github.com/user-attachments/assets/4c01ac82-ca34-44da-ae46-8e78f16f0a97" />
<img alt="jackett_2" src="https://github.com/user-attachments/assets/847b16a0-20dc-4039-9e36-edf71d431f96" />

TorrentSearch only supports public indexers. To filter the list, click the `Show all` menu button under the `Type` column and select `Public`.

<img alt="jackett_2" src="https://github.com/user-attachments/assets/f60013d3-3d01-49b5-9c30-3bd199d83228" />
<img alt="jackett_3" src="https://github.com/user-attachments/assets/b1225c1a-3037-4cb8-94e3-664f203d5d50" />

Select the indexer you want to add, then scroll to the bottom and click the `Add Selected` button. Once added, your dashboard should look like this.

<img alt="jackett_6" src="https://github.com/user-attachments/assets/45179b67-17b5-4feb-b2a2-73a5a3bfeec3" />

Before adding it to TorrentSearch make sure the indexer is working. For that, you can perform a test search.

<img alt="jackett_5" src="https://github.com/user-attachments/assets/8c368288-7156-4721-8449-bab52b366ecd" />
<img alt="jackett_5_1" src="https://github.com/user-attachments/assets/2d71b257-7e95-465f-8c2b-5fa11e9a2150" />

## Adding to TorrentSearch

Go to `Settings > Search providers` and then click `+` button.

<div align="center">
<img src="https://github.com/user-attachments/assets/f7c34b39-5ac4-4f0c-b2a1-06f87d22d6ec" width="30%" />
<img src="https://github.com/user-attachments/assets/a4447ee3-a0ff-4257-9660-cbe340eca4e0" width="30%" />
<img src="https://github.com/user-attachments/assets/a6ab8a03-ad84-4c37-b5ee-6002129a5888" width="30%" />
</div>

You will see a `Add search provider` screen. Now, on your PC you have to copy indexer URL and the API key from the Jackett Web UI.

<img alt="jackett_6" src="https://github.com/user-attachments/assets/ceaa8576-fd00-4edc-8747-2d6888822308" />

> [!IMPORTANT]
> 
> The `localhost` or `[::1]` must be replaced from the the indexer URL with your PC IP address.
>
> For example: When you click the `Copy Torznab Feed` you will get something like this:
>
> `http://[::1]:9117/api/v2.0/indexers/linuxtracker/results/torznab/`
>                              or
> `http://localhost:9117/api/v2.0/indexers/linuxtracker/results/torznab/`
> 
> Replace it with:
>
> `http://<PC IP address>:9117/api/v2.0/indexers/linuxtracker/results/torznab/`

<div align="center">
<img src="https://github.com/user-attachments/assets/d2a4b852-4f11-45e5-a68b-af46e513b70a" width="30%" />
</div>

If the indexer specializes in only one category, you can select it in the `Category` field; otherwise, leave it set to the default (`All`).
The `Safety status` field tells TorrentSearch whether the indexer is safe or not. If you select `Unsafe`, the indexer will be automatically disabled when you turn off `Enable NSFW mode`.

When you're done, enable it and perform a search to see if it works or not.

<div align="center">
<img src="https://github.com/user-attachments/assets/3aa8abfb-9767-42b6-8bbb-c7df9a1f3ed8" width="30%" />
<img src="https://github.com/user-attachments/assets/ddd534e1-538c-46d0-8a09-9279f576153e" width="30%" />
</div>

If the search doesn’t return any results, first check whether Jackett is running on your PC. If it is, check the Jackett logs in your terminal (when running manually) or through its Web UI (when installed as a service) for any error messages. If the issue persists, open an [issue](https://github.com/prajwalch/TorrentSearch/issues).

<img alt="Screenshot_20250902_153815" src="https://github.com/user-attachments/assets/c07286e4-5963-4853-a036-b4e25b515c40" />

Scroll to bottom and click `View logs` button.
<img alt="Screenshot 2025-09-04 at 11-18-28 Jackett" src="https://github.com/user-attachments/assets/bef08dad-7cba-4cf3-8e9f-e167d540e751" />
<img alt="Screenshot 2025-09-02 at 15-39-17 Jackett" src="https://github.com/user-attachments/assets/aadf98cf-20ad-412e-a230-213b39e652c4" />