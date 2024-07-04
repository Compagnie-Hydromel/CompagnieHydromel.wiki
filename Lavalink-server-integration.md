# Requirements
- Java 17 or higher

# Installation

Download the latest Lavalink.jar from [GitHub](https://github.com/lavalink-devs/Lavalink/releases/latest).

# Configuration

Create a new file called `application.yml` in the same directory as the Lavalink.jar file.

```yaml
server: # REST and WS server
  port: 2333
  address: 127.0.0.1
spring:
  main:
    banner-mode: log
lavalink:
  plugins:
    # Replace VERSION with the current version as shown by the Releases tab or a long commit hash for snapshots.
    - dependency: "dev.lavalink.youtube:youtube-plugin:1.3.0"
      snapshot: false # Set to true if you want to use a snapshot version.
  server:
    password: "youshallnotpass"
    sources:
      youtube: false
      bandcamp: true
      soundcloud: true
      twitch: true
      vimeo: true
      mixer: true
      http: true
      local: false
    bufferDurationMs: 400
    youtubePlaylistLoadLimit: 6 # Number of pages at 100 each
    youtubeSearchEnabled: true
    soundcloudSearchEnabled: true
    gc-warnings: true

metrics:
  prometheus:
    enabled: false
    endpoint: /metrics

sentry:
  dsn: ""
#  tags:
#    some_key: some_value
#    another_key: another_value

logging:
  file:
    max-history: 30
    max-size: 1GB
  path: ./logs/

  level:
    root: INFO
    lavalink: INFO

plugins:
  youtube:
    enabled: true # Whether this source can be used.
    allowSearch: true # Whether "ytsearch:" and "ytmsearch:" can be used.
    allowDirectVideoIds: true # Whether just video IDs can match. If false, only complete URLs will be loaded.
    allowDirectPlaylistIds: true # Whether just playlist IDs can match. If false, only complete URLs will be loaded.
    # The clients to use for track loading. See below for a list of valid clients.
    # Clients are queried in the order they are given (so the first client is queried first and so on...)
    clients:
      - MUSIC
      - ANDROID
      - WEB

    # You can configure individual clients with the following.
    # Any options or clients left unspecified will use their default values
    # for those individual clients.
    # Client configurations will ONLY take effect if the client is registered above,
    # otherwise they are ignored.
    # ---------------- WARNING ----------------
    # This part of the config is for DEMONSTRATION PURPOSES ONLY!
    # Do NOT use this config before understanding what the options do.
    # You do NOT need to copy this config just because it is published here.
    # ---------------- WARNING ----------------
    WEB: # names are specified as they are written below under "Available Clients".
      # This will disable using the WEB client for video playback.
      playback: false
    TVHTML5EMBEDDED:
      # The below config disables everything except playback for this client.
      playlistLoading: false # Disables loading of playlists and mixes for this client.
      videoLoading: false # Disables loading of videos for this client (playback is still allowed).
      searching: false # Disables the ability to search for videos for this client.
```

in the password section replace `youshallnotpass` with your desired password and change the password in the `.env` file in our python project.
```env
...
LAVALINK_PASSWORD = "youshallnotpass"
...
```

# Running

Run the following command to start Lavalink:

```bash
java -jar Lavalink.jar
```

## Debian Service (Optional)

Create a new file called `lavalink.service` in `/etc/systemd/system/` with the following content:

```ini
[Unit]
# Describe the service
Description=Lavalink Service

# Configure service order
After=syslog.target network.target

[Service]
# The user which will run Lavalink
User=lavalink

# The group which will run Lavalink
Group=lavalink

# Where the program should start
WorkingDirectory=/usr/local/lib/lavalink/

# The command to start Lavalink
ExecStart=java -Xmx4G -jar /usr/local/lib/lavalink/Lavalink.jar

# Restart the service if it crashes
Restart=on-failure

# Delay each restart by 5s
RestartSec=5s

[Install]
# Start this service as part of normal system start-up
WantedBy=multi-user.target
```

put your lavalink jar and `application.yml` in `/usr/local/lib/lavalink/` and run the following commands:

```bash
sudo useradd -r -U lavalink

sudo chown -R lavalink:lavalink /usr/local/lib/lavalink

sudo systemctl enable lavalink
sudo systemctl start lavalink
```

## Useful Links 
- https://lavalink.dev/getting-started/
