
## Services

Services with the ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) icon are part of the 'Downloader' stack.

Services with the ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) icon are part of the 'Watcher' stack.

- [NZBHydra2](Service-Configuration%3A-Nzbhydra2) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Sabnzbd](Service-Configuration%3A-Sabnzbd) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Transmission](Service-Configuration%3A-Transmission) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Jackett](Service-Configuration%3A-Jackett) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Radarr](Service-Configuration%3A-Radarr) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Sonarr](Service-Configuration%3A-Sonarr) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Traktarr](Service-Configuration%3A-Traktarr) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Medusa](Service-Configuration%3A-Medusa) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Headphones](Service-Configuration%3A-Headphones) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [LazyLibrarian](Service-Configuration%3A-Lazylibrarian) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Mylar](Service-Configuration%3A-Mylar) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
- [Bazarr](Service-Configuration%3A-Bazarr) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
<!--- [Telegram Bots](Service-Configuration%3A-Telegram-Bots)-->
- [Plex](Service-Configuration%3A-Plex) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)
- [Advanced Plex Modifications](Advanced%3A-Plex) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)
<!--- [Tautulli](Service-Configuration%3A-Tautulli) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)
- [Ombi](Service-Configuration%3A-Ombi) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)-->

## Service Port Matrix

There's a lot of services included in these stacks. If you need to configure firewalls, here's what you need to know:

| Service           | Description        | Filename             | Stack Name                                             | Port  |  
| --------------    | ------------------ | -------------------- | ------------------------------------------------------ | ----- |  
| rclone            | Remote Control API | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 5572  |  
| nzbhydra          | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 5076  |  
| radarr            | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 7878  |  
| sonarr            | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 8989  |  
| sabnzbd           | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 8080  |  
| medusa            | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 8081  |  
| headphones        | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 8181  |  
| lazylibrarian     | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 5299  |  
| mylar             | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 8090  |  
| bazarr            | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 6767  |  
| jackett           | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 9117  |  
| transmission      | Web UI             | `docker-compose.yml` | ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) Download | 9091  |  
| rclone            | Remote Control API | `plex-compose.yml`   | ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) Watch          | 5573  |  
| plex              | Web UI             | `plex-compose.yml`   | ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) Watch          | 32400 |  
| WebTools              | WebTools Plugin for Plex (Optional) **\***             | `plex-compose.yml`   | ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) Watch          | 32400 |  
| sqlite-web_radarr | Web UI             | `edit-dbs.yml`       | Debug                                                  | 8082  |  
| sqlite-web_sonarr | Web UI             | `edit-dbs.yml`       | Debug                                                  | 8083  |  

**\***: WebTools is not installed by default. See [Advanced Plex](Advanced%3A-Plex) for details.