|key|default|meaning|
|---|-------|-------|
|port|8080|HTTP port to listen on|
|lockTimeout|30|Number of seconds to wait before releasing inactive sessions|
|channelTimeout|7|Number of seconds that a burner can remain on until it's automatically shut down|
|channels|`[11,12,13]`|The GPIO pins to map to channels|
|logPath|null|A file to log to. Only logs to stderr if omitted|