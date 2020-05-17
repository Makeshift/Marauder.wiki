## Maintenance

There are a couple of sometimes-useful maintenance scripts provided, especially for Rclone.

<a id="dedupe"></a>
### Dedupe

There is a script that will iterate over all provided team drives and dedupe them using [Rclone's "newest" dedupe mode](https://rclone.org/commands/rclone_dedupe/). It can be ran using the following command:

```bash
docker-compose exec rclone dedupe
```