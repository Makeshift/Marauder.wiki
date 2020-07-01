#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Headphones 
Headphones is an automatic music downloader.

- Navigate to the web UI on port `8181`
- Navigate to the `Settings` page (Cog at the top right)

**In the `Download Settings` Tab**

| Setting Name          | Value                                                 |  
| --------------        | ----------------------------------------------------- |  
| **Usenet**              |                                                       |  
| (Radio Button) | Sabnzbd |
| SABnzbd Host                      | `localhost:8080`                                      |  
| Sabnzbd API key                         | The API key you saved from the SABnzbd section        |  
| SABnzbd category                    | headphones                                                 |  
| Music Download Directory | `/shared/merged/downloads/sabnzbd/headphones` |
| **Torrents** ||
| (Radio Button) | Transmission |
| Transmission Host | http://localhost:9091 |
| Music Download Directory | `/shared/merged/downloads/transmission/headphones` |

- Click 'Save Changes' at the bottom left

**In the `Search Providers` tab**

| Setting Name             | Value                                                 |  
| --------------           | ----------------------------------------------------- |  
| **NZBs**                 |                                                       |  
| Custom Newznab Providers | Ticked                                                |  
| Newznab Host             | `http://localhost:5076`                               |  
| Newznab API              | The key you noted down in the NZBHydra section        |  
| **Torrents** ||
| (Tick) Jackett/Torznab Providers | Enter each provider configured in Jackett |

**In the `Quality & Post Processing` tab**

| Setting Name                         | Value                                                 |  
| --------------                       | ----------------------------------------------------- |  
| **Quality**                          |                                                       |  
| Highest Quality including lossless   | Ticked (Optional)                                     |  
| **Post-Processing**                  |                                                       |  
| Move Downloads to Destination Folder | Ticked                                                |  
| Replace existing folders?            | Ticked (Optional)                                     |  
| Keep original folder (i.e copy)      | Ticked (Optional)                                     |  
| Rename Files                         | Ticked (Optional)                                     |  
| Correct metadata                     | Ticked (Optional)                                     |  
| Delete leftover files                | Ticked (Optional)                                     |  
| Keep original nfo                    | Ticked (Optional)                                     |  
| Embed lyrics                         | Ticked (Optional)                                     |  
| Embed album art in each file         | Ticked (Optional)                                     |  
| Add album art jpeg to album folder   | Ticked (Optional)                                     |  
| Destination Directory                | `/shared/merged/Media/Music`                          |  

- Click 'Save Changes' at the bottom left

**In the `Advanced Settings` tab**

| Setting Name                                       | Value                                                 |  
| --------------                                     | ----------------------------------------------------- |  
| **Renaming Options**                               |                                                       |  
| Folder Format                                      | `$Artist - $Album ($Year)`                            |  
| File Format                                        | `$Track - $Title`                                     |  
| **Miscellaneous**                                  |                                                       |  
| Automatically include extras when adding an artist | Single, Ep, Compilation                               |  
| Only include 'official' extras                     | Ticked                                                |  
| Automatically mark all albums as wanted            | Ticked                                                |  

- Click 'Save Changes' at the bottom left

**In the `Manage` Menu (At the top)**
- You can scan your current collection here.
