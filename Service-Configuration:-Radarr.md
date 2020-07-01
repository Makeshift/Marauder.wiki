#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Radarr 

- Navigate to the web UI on port `7878`
- Navigate to the `Settings` page

**In the `Media Management` tab**

- Click the 'Advanced Settings' toggle at the top right to 'Shown'.

The movie and folder formats were chosen to make importing easier in the case of losing the Radarr database. However, they are fairly optional.

| Setting Name                    | Value                                                                                                                                                    |  
| ------------------------------- | ---------------------------------                                                                                                                        |  
| **Movie Naming**                |                                                                                                                                                          |  
| Rename Movies                   | Yes                                                                                                                                                      |  
| Replace Illegal Characters      | Yes                                                                                                                                                      |  
| Colon Replacement Format        | Replace with Space Dash Space                                                                                                                            |  
| Standard Movie Format           | `{Movie Title} ({Release Year}) ({IMDb Id}) {{Quality Full}}`                                                                                            |  
| Movie Folder Format             | `{Movie TitleThe} ({Release Year}) ({IMDb Id})`                                                                                                          |  
| **Folders**                     |                                                                                                                                                          |  
| Automatically Rename Folders    | (Optional - May be a bad idea if you have a large collection that doesn't currently follow the above folder format) Yes                                  |  
| Movie Paths Default to Static   | (Optional - If you don't tick the above, this won't do much) No                                                                                          |  
| **Importing**                   |                                                                                                                                                          |  
| Skip Free Space Check           | Yes                                                                                                                                                      |  
| Use Hardlinks instead of Copy   | No                                                                                                                                                       |  
| Import Extra Files              | Yes                                                                                                                                                      |  
| Extra File Extensions           | `srt,nfo`                                                                                                                                                |  
| **File Management**             |                                                                                                                                                          |  
| Analyse video files             | No ||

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
| Category      | radarr                                                |

- Press the `+` to add a new download client
- Click 'Transmission'

| Setting Name  | Value                                                 |
|-------------- |-----------------------------------------------------  |
| Name          | Transmission                                          |
| Host          | localhost                                             |
| Port          | 9091                                                  |
| Directory      | `/shared/merged/downloads/transmission/radarr`       |

**Add movie library**
- Click 'Add Movies' at the top left
- Either bulk import your current library, or add a new movie to configure the default library. It should be under `/shared/merged`, eg `/sharged/merged/Media/Movies`.