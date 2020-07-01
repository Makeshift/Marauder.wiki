#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Sonarr 

- Navigate to the web UI on port `8989`
- Navigate to the `Settings` page

**In the `Media Management` tab**

- Click "Show Advanced" at the top

| Setting Name                    | Value                                                                                                                                                       |  
| ------------------------------- | ---------------------------------                                                                                                                           |  
| **Episode Naming**              |                                                                                                                                                             |  
| Rename Episodes                 | Yes                                                                                                                                                         |  
| Replace Illegal Characters      | Yes |
| Standard Episode Format         | `{Series TitleTheYear} - S{season:00}E{episode:00} - {Episode Title} ({Quality Full})`                                                                      |  
| Daily Episode Format            | `{Series TitleTheYear} - {Air-Date} - {Episode Title} ({Quality Full})`                                                                                     |  
| Anime Episode Format            | `{Series TitleTheYear} - S{season:00}E{episode:00} - {Episode Title} ({Quality Full})`                                                                      |  
| Series Folder Format            | `{Series TitleTheYear} ({ImdbId})`                                                                                                                          |  
| **Folders** ||
| Delete empty folders | Yes |
| **Importing**                   |                                                                                                                                                             |  
| Skip Free Space Check           | Yes                                                                                                                                                         |  
| Use Hardlinks instead of Copy   | No                                                                                                                                                          |  
| Import Extra Files              | Yes                                                                                                                                                         |  
| Extra File Extensions           | `srt,nfo`                                                                                                                                                   |  
| **File Management**             |                                                                                                                                                             |  
| Analyse video files             | No |
| **Root Folders**                | ~~`/shared/merged/Media/TV`~~ **Warning:** With the current version of Sonarr V3 I've found setting this will cause Sonarr to hang in D state indefinitely. |  


**In the `Indexers` tab**
- Press the `+` to add a new indexer
- Click `Newznab`

| Setting Name  | Value                                             |
|-------------- |------------------------------------------------   |
| Name          | NZBHydra2                                         |
| URL           | `http://localhost:5076`                           |
| API Key       | The key you noted down in the NZBHydra section    |

- Press the `+` to add a new indexer
- Click `Torznab`
- Enter information from Jackett, repeat for each provider

**In the `Download Client` tab**
- Press the `+` to add a new download client
- Click 'SABnzbd'

| Setting Name  | Value                                                 |
|-------------- |-----------------------------------------------------  |
| Name          | SABnzbd                                               |
| Host          | localhost                                             |
| Port          | 8080                                                  |
| API Key       | The API key you noted down from the SABnzbd section   |
| Category      | sonarr                                                |

- Press the `+` to add a new download client
- Click 'Transmission'

| Setting Name  | Value                                                 |
|-------------- |-----------------------------------------------------  |
| Name          | Transmission                                          |
| Host          | localhost                                             |
| Port          | 9091                                                  |
| Directory      | `/shared/merged/downloads/transmission/sonarr`       |

- In the settings for download clients

| Setting Name                    | Value                                                 |  
| --------------                  | ----------------------------------------------------- |  
| **Completed Download Handling** |                                                       |  
| Remove                          | Yes                                                   |  
| **Failed Download Handling**    |                                                       |  
| Remove                          | Yes                                                   |  

**In the `Series` Menu**
If you have existing series, click 'Import'. If not, click 'Add New' and follow the instructions for adding the root directory `/shared/merged/Media/TV`.
