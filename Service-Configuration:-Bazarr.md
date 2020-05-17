#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Bazarr 
Bazarr is an automatic subtitle downloader that is compatible with some of the other services here.

- Navigate to the web UI on port `6767`
- Follow the wizard to set up using the below settings

**In the `General` tab**

| Setting Name                   | Value                                                 |  
| --------------                 | ----------------------------------------------------- |  
| **Path Mappings For TV Shows** |                                                       |  
| **Path for Sonarr**            | **Path for Bazarr**                                   |  
| `/shared/merged/Media/TV`      | `/shared/merged/Media/TV`                             |  
| **Path Mappings for Movies**   |                                                       |  
| **Path for Radarr**            | **Path for Bazarr**                                   |  
| `/shared/merged/Media/Movies`  | `/shared/merged/Media/Movies`                         |  

- Click 'Next'

**In the `Subtitles` tab**

| Setting Name                | Value                                                 |  
| --------------              | ----------------------------------------------------- |  
| **Subtitles Providers**     | This section will have to be configured by you.       |  
| **Subtitles Languages**     |                                                       |  
| Enabled Languages           | Optional                                              |  
| **Series default settings** |                                                       |  
| Default Enabled             | Yes                                                   |  
| Languages                   | Optional                                              |  
| **Movie Default Settings**  |                                                       |  
| Default Enabled             | Yes                                                   |  
| Languages                   | Optional                                              |  

- Click 'Next'

**In the `Sonarr` tab**

| Setting Name            | Value                                                      |  
| --------------          | -----------------------------------------------------      |  
| **Connection Settings** |                                                            |  
| Use Sonarr              | Yes                                                        |  
| Hostname or IP Address  | localhost                                                  |  
| Listening Port          | 8989                                                       |  
| API Key                 | Found in Sonarr Settings -> General -> Security -> API Key |  

- Click 'Test'
- Click 'Next'

**In the `Radarr` tab**

| Setting Name            | Value                                                      |  
| --------------          | -----------------------------------------------------      |  
| **Connection Settings** |                                                            |  
| Use Radarr              | Yes                                                        |  
| Hostname or IP Address  | localhost                                                  |  
| Listening Port          | 7878                                                       |  
| API Key                 | Found in Radarr Settings -> General -> Security -> API Key |  

- Click 'Test'
- Click 'Save'
- Click the 'Here' restart prompt
