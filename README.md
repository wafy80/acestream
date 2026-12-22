![Docker Pulls](https://img.shields.io/docker/pulls/wafy80/acestream)
![Docker Image Size](https://img.shields.io/docker/image-size/wafy80/acestream)
![Docker Build](https://github.com/wafy80/acestream/actions/workflows/image-build.yml/badge.svg)
[![pages-build-deployment](https://github.com/wafy80/acestream/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/wafy80/acestream/actions/workflows/pages/pages-build-deployment)

# 🚀 AceStream Docker Image
Stream your favorite P2P content effortlessly with AceStream in a lightweight Docker container. No setup hassle—just run and play!

## 🌟 Features
- **Easy Setup**: Start streaming in seconds with a single command.
- **Lightweight**: Minimal image size for fast deployment.
- **Customizable**: Configure ports and parameters to suit your needs.
- **Compatible**: Works seamlessly with media players like VLC.
- **Live TV Playlist (M3U)**: A ready-to-use playlist of sports and entertainment channels, with stream URLs pointing directly to the AceStream engine.
- **Electronic Program Guide (EPG)**: An auto-updated XMLTV guide for the playlist channels, published on GitHub Pages and refreshed automatically on a schedule.
- **Live TV Search**: A web app to search the engine's channel catalog and generate M3U playlists, XMLTV EPG or JSON on the fly (with HLS support and custom channels).

## 🛠 Requirements
- **Docker** installed on your system.
- A stable internet connection for smooth P2P streaming.
- **Python 3** with `pip` only if you want to run the Live TV Search app locally (see the next section).

## 🚀 Quick Start
Run the following command to start the container:
```bash
docker run -d -p 6878:6878 wafy80/acestream
```

### 🎥 Access Your Stream
Use this URL in your favorite media player (e.g., VLC):
```
http://<host_address>:6878/ace/getstream?id=<content_id>
```
Replace `<host_address>` with your system's IP or hostname and `<content_id>` with the content ID you want to stream.

### 📺 Ready-to-use Live TV Playlist (M3U)
The repository ships with a complete playlist in [`docs/playlist.m3u`](docs/playlist.m3u): more than 70 channels (Match!, Eleven Sports, DAZN, beIN Sports, TNT/Sky Sports, Polsat Sport, Canal+ Sport, Eurosport, Ziggo Sport, ESPN, NBA TV, etc.). Each entry is a standard `#EXTINF` line with `tvg-id`, `tvg-logo` and `group-title` followed by the stream URL:
```
#EXTINF:-1 tvg-id="..." tvg-logo="..." group-title="Sport",Channel name
http://<host_address>:6878/ace/getstream?id=<content_id>
```
The playlist header also wires the EPG automatically (`url-tvg` → the XMLTV guide, see the next section).

How to use it:
1. Download `docs/playlist.m3u` (or copy it from this repository).
2. Open it with your media player or import it into an IPTV app (VLC: *Media → Open File*; TiviMate/OTT Navigator/Kodi IPTV Simple Client: use the file or a URL pointing to it).
3. If you play the playlist on another device (e.g., phone or TV), replace `127.0.0.1` in the stream URLs with the Docker host's IP/hostname, or make the engine reachable on a network interface (`--bind-all` / correct port mapping).
4. Channels are AceStream content IDs (P2P), so an internet connection is required and availability depends on the seeders.

Custom channels for the Live TV Search app can be added in `livetv/cust/cust.json` (see below); the same app can also serve custom M3U files stored in `livetv/cust/`.

## 📅 Electronic Program Guide (EPG)
The EPG is an [XMLTV](https://epg.xmltv.org/) guide (`docs/epg.xml`) containing channels and programmes for the channels in the playlist, with titles, descriptions, icons and timings.

- **Host / download**: the processed guide is published on GitHub Pages at:
  ```
  https://wafy80.github.io/acestream/epg.xml
  ```
  and is referenced automatically by the `url-tvg` header of `docs/playlist.m3u`.
- **How it is built** (`scripts/process_epg.py`):
  1. downloads the source XMLTV from `https://iptvx.one/EPG_NOARCH` (gzipped);
  2. keeps only the channels and programmes whose `tvg-id` exists in `docs/playlist.m3u` (everything else is removed);
  3. transliterates Cyrillic text to Latin (unidecode), preserving the `⋗` live marker;
  4. writes the result to `docs/epg.xml`.
- **Automatic updates**: the GitHub Actions workflow `.github/workflows/daily-epg.yml` runs on a schedule (every Monday, Wednesday and Friday at 09:00 UTC) and on manual dispatch, regenerates and commits the updated EPG.
- **Using it in players**:
  - M3U playlist: nothing to do — the `url-tvg` header of the playlist points to the guide (as already set in `docs/playlist.m3u`).
  - Standalone XMLTV: point your player's EPG/XMLTV setting to `https://wafy80.github.io/acestream/epg.xml` (IPTV apps, Kodi PVR settings, or VLC's EPG preferences via its XMLTV URL option).
- **Regenerate manually** (after editing the playlist or the source):
  ```bash
  pip install requests unidecode
  python3 scripts/process_epg.py
  ```
  This rewrites `docs/epg.xml`; commit it to publish the new guide.

## 🔎 Live TV Search (web app)
`livetv/` contains a small Flask app that queries the AceStream engine API and turns the channel catalog into playlists on demand. It also supports channels defined in `livetv/cust/cust.json` (name → `[channel_id, tvg-chno]`), which get the `Cust` category and a custom `tvg-id`/EPG entry.

**Requirements**: Python 3 with `flask`, `requests`, `lxml`, `unidecode` and `beautifulsoup4`.

**Run it**:
```bash
pip install flask requests lxml unidecode beautifulsoup4
python3 livetv/search.py 6880        # port defaults to 6880
```
Then open:
- `http://<host_address>:6880/` — home page with a link to the generated playlist
- `http://<host_address>:6880/search.m3u` — M3U playlist of the matching channels

The app connects to the AceStream engine through:
- `proxy` (default: `$ACE_ENGINE:6878`, or `127.0.0.1:6878`) — the engine's API used for the search;
- `target` (default: `localhost:6878`) — where the generated stream URLs point (set it if the app runs on a different machine than the engine).

If the local engine is not reachable, the app automatically falls back to the public engine `api.acestream.me` (API v4).

**Endpoints**:

| Endpoint | Description |
| --- | --- |
| `/` | Home page with a link to the generated playlist |
| `/search.m3u` (also `/search.m3u8`, `/m3u`) | M3U playlist of the current results |
| `/search.m3u?hls=1` | Same, but with HLS (`manifest.m3u8`) stream URLs |
| `/search.m3u?json=1` | JSON data of the channels (including EPG info) |
| `/search.m3u?xml_epg=1` | XMLTV EPG; the playlist header points to it automatically |
| `/search.m3u?url=1` | Redirect to a single bare stream URL |
| `/m3u/<filename>` | Serve a custom playlist from `livetv/cust/<filename>.m3u` |
| `/w3u` | W3U playlist |
| `/update` | Runs the bundled update routine (`livetv.py`) to refresh playlists |

**Filters (query parameters for `/search.m3u` and friends)**: `query` (search pattern), `name` (exact channel names, repeatable), `category` (e.g. `Sport`), `page_size`, `after` (only channels available in the last N hours), `zone` (timezone for EPG timestamps), `api_version` (1 or 4), plus `debug` to append availability/bitrate info to channel names.

**Custom channels**: edit `livetv/cust/cust.json`:
```json
{
  "My Channel [XX]": ["12345", 300]
}
```
The key is the channel name as returned by the engine, the value is `[channel_id, tvg-chno]`; the app uses the custom `channel_id` for `tvg-id`/EPG and the number for channel ordering.

## 🗂 Repository Layout
- `Dockerfile` — builds the AceStream engine image (exposes port 6878).
- `docs/playlist.m3u` — ready-to-use M3U playlist with EPG link.
- `docs/epg.xml` — processed XMLTV guide (auto-updated).
- `livetv/search.py` — Flask app serving playlists/EPG/JSON and custom files.
- `livetv/acestream_search.py` — engine: queries the API, builds M3U/XMLTV/JSON, supports custom channels.
- `livetv/cust/` — custom channels (`cust.json`) and custom M3U playlists.
- `scripts/process_epg.py` — EPG download/filter/transliteration pipeline.
- `.github/workflows/` — `daily-epg.yml` (EPG refresh), `image-build.yml` (Docker image build/publish), `sync-readme.yml` (README sync to Docker Hub).

## 🔌 Exposed Ports
- **6878**: HTTP port for the web interface and video streams.
- **8621 (optional)**: UDP port for P2P traffic (improves performance).
- **6880 (optional)**: HTTP port of the Live TV Search app when run locally (not part of the Docker image).

## ⚙️ Advanced Configuration
### Enable UDP for Better Performance
Expose the UDP port 8621 with this command:
```bash
docker run -d -p 6878:6878 -p 8621:8621/udp wafy80/acestream
```

### Customize Parameters
Add custom parameters to configure AceStream:
```bash
docker run -d -p 6878:6878 wafy80/acestream --client-console --bind-all --max-peers=50
```

### Run the Live TV Search app next to the engine
The Docker image contains only the AceStream engine. To use the Live TV Search app, run it separately (e.g., on the host with port 6878 published, or in another container attached to the same Docker network) and let it reach the engine via `ACE_ENGINE`/`ACE_PORT` (or the `proxy`/`target` parameters). Generated playlists will then point to the engine's reachable address.

## 📊 Monitor the Service
Check the status of AceStream with this command:
```bash
wget -q -t1 -O- 'http://127.0.0.1:6878/webui/api/service?method=get_version'
```

## 🔗 Useful Links
- [AceStream Official Website](https://acestream.org)
- [Docker Hub Repository](https://hub.docker.com/r/wafy80/acestream)
- [GitHub Project](https://github.com/wafy80/acestream)
- [Generated EPG (XMLTV)](https://wafy80.github.io/acestream/epg.xml)
- [Playlist (M3U)](https://github.com/wafy80/acestream/blob/main/docs/playlist.m3u)

## 🤝 Contribute
Have ideas or found an issue? Open a pull request or report it in the [Issues](https://github.com/wafy80/acestream/issues) section.

## 📜 License
This project is distributed under the **WTFPL** license. See the `LICENSE` file for more details.

---

🎉 **Start streaming now and enjoy the power of AceStream in Docker!**
