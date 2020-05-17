
## Services

Services with the ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) icon are part of the 'Downloader' stack.

Services with the ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) icon are part of the 'Watcher' stack.

[NZBHydra2](Service-Configuration:-Nzbhydra2.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Sabnzbd](Service-Configuration:-Sabnzbd.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
<!--[Transmission](Service-Configuration:-Transmission.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)-->
<!--[Jackett](Service-Configuration:-Jackett.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)-->
[Radarr](Service-Configuration:-Radarr.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Sonarr](Service-Configuration:-Sonarr.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Traktarr](Service-Configuration:-Traktarr.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Medusa](Service-Configuration:-Medusa.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Headphones](Service-Configuration:-Headphones.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[LazyLibrarian](Service-Configuration:-Lazylibrarian.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Mylar](Service-Configuration:-Mylar.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
[Bazarr](Service-Configuration:-Bazarr.md) ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png)
<!--[Telegram Bots](Service-Configuration:-Telegram-Bots.md)-->
[Plex](Service-Configuration:-Plex.md) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)
<!--[Advanced Plex Modifications](Service-Configuration:-Advanced-Plex-Modifications)-->
<!--[Tautulli](Service-Configuration:-Tautulli.md) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)
[Ombi](Service-Configuration:-Ombi.md) ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png)-->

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
| rclone            | Remote Control API | `plex-compose.yml`   | ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) Watch          | 5573  |  
| plex              | Web UI             | `plex-compose.yml`   | ![watch stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/watch.png) Watch          | 32400 |  
| sqlite-web_radarr | Web UI             | `edit-dbs.yml`       | Debug                                                  | 8082  |  
| sqlite-web_sonarr | Web UI             | `edit-dbs.yml`       | Debug                                                  | 8083  |  