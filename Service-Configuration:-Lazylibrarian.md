#### ![download stack](https://github.com/Makeshift/Marauder/blob/master/docs/images/download.png) LazyLibrarian 
LazyLibrarian is an automatic ebook downloader.

- Navigate to the web UI on port `5299`
- Navigate to the `Config` page

**In the `Downloaders` tab**

| Setting Name         | Value                                                 |  
| --------------       | ----------------------------------------------------- |  
| **Usenet**           |                                                       |  
| Use Sabnzbd+         | Ticked                                                |  
| SABnzbd Host         | `localhost`                                           |  
| SABnzbd Port         | `8080`                                                |  
| Sabnzbd API key      | The API key you saved from the SABnzbd section        |  
| Use SABnzbd category | lazylibrarian                                         |  
| **Torrents** ||
| (Tick) Use Transmission ||
| Transmission Host | `localhost` |
| Transmission Port | `9091` |
| Download directory | `/shared/merged/downloads/transmission/lazylibrarian` |

**In the `Providers` tab**

| Setting Name          | Value                                                 |  
| --------------        | ----------------------------------------------------- |  
| **Newznab Providers** |                                                       |  
| Name                  | NZBHydra2                                             |  
| Newznab URL #0        | `http://localhost:5076`                               |  
| Newznab API #0        | The key you noted down in the NZBHydra section        |  
| **Torznab Providers** ||
| Each of the Torznab providers configured in Jackett | You have to press save after each one to get it to give you another box. |

- Make sure you tick the tiny tickbox at the top right of the NZBHydra2 box and the Torznab provider boxes to enable them.

**In the `Processing` tab**

| Setting Name                         | Value                                                 |  
| --------------                       | ----------------------------------------------------- |  
| **Status**                           |                                                       |  
| Missing Book Status                  | Wanted                                                |  
| New Book Status                      | Wanted                                                |  
| New AudioBook Status                 | Skipped (Optional)                                    |  
| New Authors eBook Status             | Skipped                                               |  
| New Authors AudioBook Status         | Skipped                                               |  
| New Series Status                    | Wanted                                                |  
| **Folders**                          |                                                       |  
| Download Directories                 | `/shared/merged/downloads/sabnzbd/lazylibrarian`    |  
| eBook Library Folder                 | `/shared/merged/Media/Books/`                         |  
| AudioBook Library Folder             | `/shared/merged/Media/Audiobooks`                     |  
| **Miscellaneous**                    |                                                       |  
| Rename existing books on libraryscan | Ticked                                                |  

- Click 'Save Changes' at the bottom left
