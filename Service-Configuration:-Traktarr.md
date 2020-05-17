#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Traktarr 
Traktarr can automatically add new TV series and movies to Sonarr & Radarr based on Trakt lists.

- First, copy the file `traktarr.json.template` to `traktarr.json`. 
 
**Note:** My Traktarr settings are probably *very* extreme for most people. You will likely need to edit these.

- Update the following fields in the JSON object:

| Setting Key   | Value                                                 |
|-------------- |-----------------------------------------------------  |
| radarr.api_key          |     Found in Radarr Settings -> General -> Security -> API Key |
| sonarr.api_key | Found in Sonarr Settings -> General -> Security -> API Key |
| omdb.api_key | You can generate a key [here](http://www.omdbapi.com/apikey.aspx) |
| trakt.client_id <br> trakt.client_secret | You can generate these [here](https://trakt.tv/oauth/applications/new) |

- You will need to restart the container for it to pick up the changes: `docker-compose restart traktarr`