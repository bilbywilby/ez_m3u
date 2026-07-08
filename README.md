# ez_m3u 🎵
License: MIT
PRs Welcome
A curated collection of professional streaming radio stations organized into a ready-to-use M3U playlist, plus Streamlink scripts for YouTube livestreams. Designed to consolidate focus music, deep work sessions, and ambient backgrounds into a single workflow.
## 📖 Overview
ez_m3u solves the problem of scattered streaming sources by consolidating professionally maintained radio stations into a single, click-to-play .m3u file compatible with VLC, MPV, and most modern media players. It includes a companion guide for dynamically streaming YouTube livestreams using Streamlink for channels that utilize ephemeral URLs.
 * **Zero setup:** Download the .m3u file, double-click to load in VLC.
 * **Pre-organized:** Stations categorized by mood and purpose via metadata tags.
 * **Optimized buffering:** Network caching tuned for playback stability.
 * **Dual streaming:** Combines static radio infrastructure with dynamic YouTube livestream extraction.
## 🚀 Quick Start
### 1. Clone or Download
```bash
git clone [https://github.com/YOUR_USERNAME/ez_m3u.git](https://github.com/YOUR_USERNAME/ez_m3u.git)
cd ez_m3u
```
*(Alternatively, download the latest release ZIP from GitHub).*
### 2. Load the Playlist

| Method | Steps |
| :--- | :--- |
| **Drag & Drop** | Drag focus_stations.m3u onto the VLC window. |
| **Double-Click** | If file associations are enabled, VLC opens automatically. |
| **Command Line** | vlc focus_stations.m3u (macOS/Linux/Windows). |
| **Within VLC** | **Media** \rightarrow **Open File** \rightarrow Select focus_stations.m3u. |

## 📁 Repository Structure
```text
ez_m3u/
├── README.md               # This documentation
├── LICENSE                 # MIT license
├── playlists/
│   ├── focus_stations.m3u  # Primary playlist (all genres)
│   ├── ambient.m3u         # Ambient/Downtempo subset
│   ├── classical.m3u       # Classical stations subset
│   ├── lofi.m3u            # Lo-Fi & Chill subset
│   └── jazz.m3u            # Jazz & Instrumental subset
├── streamlink/
│   ├── yt_live.sh          # Bash launcher script
│   └── commands.txt        # Pre-formatted command references
├── tools/
│   ├── validate_streams.py # Script to check stream health
│   └── generate_playlist.py# CLI playlist builder
└── docs/
    ├── troubleshooting.md  # Extended debug steps
    └── advanced-setup.md   # Headless and MPV configurations
```
## 🎼 Playlist Categories

| Category | Description | Sample Stations |
| :--- | :--- | :--- |
| **Ambient & Downtempo** | Atmospheric, meditative soundscapes | SomaFM (Groove Salad, Drone Zone), Radio France Ambient Chill |
| **Classical** | Orchestral and chamber music | WQXR, KUSC, Klara Belgium |
| **Lo-Fi & Chill** | Low-fidelity beats for relaxed focus | I Love Music Lo-Fi, SomaFM Beat Blender |
| **Jazz & Instrumental** | Sophisticated instrumental tracks | Radio Swiss Jazz, Linn Jazz, Smooth Jazz |
| **Upbeat Focus** | Energetic but non-distracting | SomaFM Indie Pop, various electronic streams |

## 🌐 M3U File Format Details
### Syntax Explanation
```text
#EXTM3U                                   # Required header
#EXTINF:-1 group-title="Category",Name    # Metadata line (duration=-1=live)
#EXTVLCOPT:network-caching=3000           # VLC-specific option (buffer in ms)
[http://stream.url/playlist.mp3](http://stream.url/playlist.mp3)            # Audio stream URL
```
### Supported Tags

| Tag | Purpose | VLC Compatibility |
| :--- | :--- | :--- |
| #EXTM3U | Mandatory playlist header | ✅ All |
| #EXTINF | Track info (duration, name) | ✅ All |
| #EXTVLCOPT | VLC playback options | ✅ VLC only |
| group-title | Categorization (Playlists view) | ✅ VLC 3.0+ |
| #EXTLOGO | Station icon URL | ✅ VLC 3.0+ |

## 📺 YouTube Live Streaming with Streamlink
Not all YouTube livestreams expose permanent URLs. For these, use Streamlink — a CLI tool that extracts the live feed and pipes it directly to VLC, bypassing browser overhead and captchas.
### Prerequisites
Ensure VLC is installed and available in your system PATH.
```bash
# macOS
brew install streamlink
# Debian/Ubuntu
sudo apt install streamlink
# Windows (winget)
winget install streamlink
# Python pip (Universal)
pip install streamlink
```
### Execution Commands
Execute these in your terminal emulator to extract and play:

| Channel | Command |
| :--- | :--- |
| **Lofi Girl (Beats)** | streamlink https://www.youtube.com/watch?v=jfKfPfyJRdk best --player vlc |
| **Lofi Girl (Synthwave)** | streamlink https://www.youtube.com/watch?v=4xDzrJKYF4s best --player vlc |
| **Lofi Girl (Jazz/Coffee)** | streamlink https://www.youtube.com/watch?v=mS6P5Z677Sg best --player vlc |
| **Chillhop Music** | streamlink https://www.youtube.com/watch?v=5yx6BWs7fK0 best --player vlc |
| **Rainy Night Lofi** | streamlink https://www.youtube.com/watch?v=V_u6S_YkY8U best --player vlc |
| **Ambient Worlds** | streamlink https://www.youtube.com/watch?v=S_P_S7fG5vA best --player vlc |

### Batch Launch Script (Optional)
Save as streamlink/yt_live.sh (macOS/Linux) and make executable (chmod +x streamlink/yt_live.sh):
```bash
#!/bin/bash
# Usage: ./yt_live.sh "lofi-beats"
CHANNEL=$1
case $CHANNEL in
  "lofi-beats") URL="[https://www.youtube.com/watch?v=jfKfPfyJRdk](https://www.youtube.com/watch?v=jfKfPfyJRdk)" ;;
  "synthwave")  URL="[https://www.youtube.com/watch?v=4xDzrJKYF4s](https://www.youtube.com/watch?v=4xDzrJKYF4s)" ;;
  "jazz-coffee")URL="[https://www.youtube.com/watch?v=mS6P5Z677Sg](https://www.youtube.com/watch?v=mS6P5Z677Sg)" ;;
  "chillhop")   URL="[https://www.youtube.com/watch?v=5yx6BWs7fK0](https://www.youtube.com/watch?v=5yx6BWs7fK0)" ;;
  *)
    echo "Unknown channel: $CHANNEL"
    exit 1
    ;;
esac
streamlink "$URL" best --player vlc
```
## 🔧 Configuration & Tuning
### Network Caching Optimization
Default network buffering (1000ms) may stutter on variable connections. Increase to 3000–5000ms:
 1. **Tools** \rightarrow **Preferences**
 2. Click **Show settings: All** (bottom-left).
 3. Navigate to **Input / Codecs** \rightarrow **Advanced**.
 4. Change **Network caching (ms)** to 3000 or 5000.
 5. Save and restart VLC.
### Alternative: Command-Line Launch
```bash
vlc --network-caching=5000 focus_stations.m3u
```
## 🛠️ Maintenance & Updates
### Validate Stream Health
Run the validation script to check HTTP status codes of the M3U entries:
```bash
python tools/validate_streams.py
```
### Auto-Updating Streams
Schedule a cron job to synchronize the playlist weekly:
```cron
# Runs every Sunday at 02:00
0 2 * * 0 curl -o ~/ez_m3u/playlists/focus_stations.m3u [https://raw.githubusercontent.com/YOUR_USERNAME/ez_m3u/main/playlists/focus_stations.m3u](https://raw.githubusercontent.com/YOUR_USERNAME/ez_m3u/main/playlists/focus_stations.m3u)
```
## ❓ Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **No sound** | Check URL expiration; verify system audio routing. |
| **VLC won't play M3U** | Re-associate .m3u extension with VLC executable. |
| **Constant buffering** | Increase network-caching parameters (see Configuration). |
| **HTTP vs HTTPS** | Fallback to http:// if strict SSL/TLS handshakes fail on older streams. |
| **Streamlink fails** | Run pip install -U streamlink to update extractors. |

## 🤝 Contributing
 1. Fork the repository.
 2. Edit playlists/focus_stations.m3u.
 3. Add the stream using the following format:
   ```text
   #EXTINF:-1 group-title="Category",Station Name
   #EXTVLCOPT:network-caching=3000
   [https://stream-url.example.com/live](https://stream-url.example.com/live)
   
   ```
 4. Verify the stream plays in VLC.
 5. Submit a pull request.
## 📜 License
This project is released under the **MIT License**. See LICENSE for full terms.
## 🙏 Acknowledgments
These stations operate independently. Please visit their respective websites to support their infrastructure:
 * SomaFM — Listener-supported, commercial-free radio.
 * Radio France
 * WQXR / KUSC / Klara
 * Radio Swiss Jazz
 * Lofi Girl / Chillhop Music
## 📊 Stats & Roadmap
 * **Total Curated Streams:** 22+
 * **Genres Covered:** 5
 * **Avg. Uptime Requirement:** 98%+

| Feature | Status |
| :--- | :--- |
| Core M3U playlist | ✅ Released |
| Streamlink integration | ✅ Released |
| Auto-validation script | 🚧 In Development |
| Web-based editor | 📅 Planned Q1 |

*"Music is the universal language of mankind." — Henry Wadsworth Longfellow*
