ez_m3u 🎵
Effortlessly curate your focus music. A curated collection of professional streaming radio stations organized into a ready-to-use M3U playlist, plus Streamlink scripts for YouTube livestreams — perfect for deep work, study sessions, and ambient backgrounds.

📖 Overview
ez_m3u solves the problem of scattered streaming sources by consolidating professionally maintained radio stations into a single, click-to-play .m3u file compatible with VLC, MPV, and most modern media players. It also includes a companion guide for dynamically streaming YouTube livestreams using Streamlink for channels that don't support static playlist URLs.

Why use ez_m3u?

Zero setup — Download the .m3u file, double-click to load in VLC
Pre-organized — Stations categorized by mood and purpose
Optimized buffering — Network caching tuned for smooth playback
Dual streaming — Static radio + dynamic YouTube livestreams
Focus-first design — Curated for productivity, not distraction
🚀 Quick Start
1. Clone or Download
git clone https://github.com/YOUR_USERNAME/ez_m3u.git
cd ez_m3u
Or download the latest focus_stations.m3u file directly and save it locally.

2. Load the Playlist
Method	Steps
Drag & Drop	Drag focus_stations.m3u onto VLC window
Double-Click	File associations enabled → VLC opens automatically
Command Line	vlc focus_stations.m3u (macOS/Linux/Windows)
Within VLC	Media → Open File → Select focus_stations.m3u
📁 Repository Structure
ez_m3u/
├── README.md              # This documentation
├── LICENSE                # MIT license
├── playlists/
│   ├── focus_stations.m3u # Primary playlist (all genres)
│   ├── ambient.m3u        # Ambient/Downtempo subset
│   ├── classical.m3u      # Classical stations subset
│   ├── lofi.m3u           # Lo-Fi & Chill subset
│   └── jazz.m3u           # Jazz & Instrumental subset
├── streamlink/
│   ├── yt_live.py         # Optional Python launcher script
│   └── commands.txt       # Pre-formatted command references
├── tools/
│   ├── validate_streams.py # Script to check stream health
│   └── generate_playlist.py # CLI playlist builder
└── docs/
    ├── troubleshooting.md
    └── advanced-setup.md
🎼 Playlist Categories
Category	Description	Sample Stations
Ambient & Downtempo	Atmospheric, meditative soundscapes	SomaFM (Groove Salad, Drone Zone), Radio France Ambient Chill
Classical	Orchestral and chamber music for concentration	WQXR, KUSC, Klara Belgium
Lo-Fi & Chill	Low-fidelity beats for relaxed focus	I Love Music Lo-Fi, SomaFM Beat Blender
Jazz & Instrumental	Sophisticated instrumental tracks	Radio Swiss Jazz, Linn Jazz, Smooth Jazz
Upbeat Focus	Energetic but non-distracting	SomaFM Indie Pop, various electronic streams
🌐 M3U File Format
Syntax Explanation
#EXTM3U
#EXTINF:-1 group-title="Category",Name
#EXTVLCOPT:network-caching=3000
http://stream.url/playlist.mp3
Supported Tags
Tag	Purpose	VLC Compatibility
#EXTM3U	Mandatory playlist header	✅ All
#EXTINF	Track info (duration, name)	✅ All
#EXTVLCOPT	VLC playback options	✅ VLC only
group-title	Categorization (Playlists view)	✅ VLC 3.0+
#EXTLOGO	Station icon URL	✅ VLC 3.0+
📺 YouTube Live Streaming with Streamlink
Not all YouTube livestreams expose permanent URLs. For these, we provide Streamlink integration — a command-line tool that extracts the live feed and pipes it directly to VLC, bypassing browser ads and captchas.

Prerequisites
# macOS
brew install streamlink

# Debian/Ubuntu
sudo apt install streamlink

# Windows (winget)
winget install streamlink

# Alternatively via pip
pip install streamlink
Ensure VLC is installed and available in your system PATH.

Execution Commands
Copy these commands into your terminal to launch individual streams:

Lo-Fi & Beats
Channel	Command
Lofi Girl (Beats)	streamlink https://www.youtube.com/watch?v=jfKfPfyJRdk best --player vlc
Lofi Girl (Synthwave)	streamlink https://www.youtube.com/watch?v=4xDzrJKYF4s best --player vlc
Lofi Girl (Jazz/Coffee)	streamlink https://www.youtube.com/watch?v=mS6P5Z677Sg best --player vlc
Chillhop Music	streamlink https://www.youtube.com/watch?v=5yx6BWs7fK0 best --player vlc
Rainy Night Lofi	streamlink https://www.youtube.com/watch?v=V_u6S_YkY8U best --player vlc
Ambient & Classical
Channel	Command
Ambient Worlds / Study	streamlink https://www.youtube.com/watch?v=S_P_S7fG5vA best --player vlc
Batch Launch Script (Optional)
Save as streamlink/yt_live.sh (macOS/Linux):

#!/bin/bash
# Usage: ./yt_live.sh "lofi-beats"

CHANNEL=$1

case $CHANNEL in
  "lofi-beats")
    URL="https://www.youtube.com/watch?v=jfKfPfyJRdk"
    ;;
  "synthwave")
    URL="https://www.youtube.com/watch?v=4xDzrJKYF4s"
    ;;
  "jazz-coffee")
    URL="https://www.youtube.com/watch?v=mS6P5Z677Sg"
    ;;
  "chillhop")
    URL="https://www.youtube.com/watch?v=5yx6BWs7fK0"
    ;;
  *)
    echo "Unknown channel: $CHANNEL"
    exit 1
    ;;
esac

streamlink "$URL" best --player vlc
Make executable: chmod +x streamlink/yt_live.sh

🔧 Configuration & Tuning
Network Caching Optimization
Default network buffering (1000ms) may cause stutters on unstable connections. Increase to 3000–5000ms:

VLC Preferences → Tools → Preferences
Click Show settings: All (bottom-left)
Navigate to Input / Codecs
Under Advanced, find Network caching (ms)
Change from 1000 to 3000 or 5000
Save and restart VLC
Alternative: Command-Line Launch
# Launch with 5000ms caching override
vlc --network-caching=5000 focus_stations.m3u
System-Wide Cache Settings (Optional)
Create/Edit ~/.config/vlc/rc.conf (Linux/macOS):

network-caching=5000
file-caching=1000
🛠️ Maintenance & Updates
Validate Stream Health
Run the included validation script periodically to detect offline stations:

python tools/validate_streams.py
Auto-Updating Streams
Create a cron job or scheduled task to refresh the playlist weekly:

# Add to crontab (runs every Sunday at 2 AM)
0 2 * * 0 curl -o ~/ez_m3u/playlists/focus_stations.m3u https://raw.githubusercontent.com/YOUR_USERNAME/ez_m3u/main/playlists/focus_stations.m3u
❓ Troubleshooting
Issue	Solution
No sound	Check that stream URLs haven't expired; try another station first
VLC won't play m3u	Re-associate .m3u files with VLC: right-click → Open With → VLC
Buffering constantly	Increase network-caching setting per configuration guide above
HTTP vs HTTPS errors	Try updating the URL to https:// version if available
Firewall blocks port 8000	Some jazz streams use non-standard ports; whitelist or switch to HTTPS streams
YouTube Streamlink fails	Reinstall Streamlink; update youtube-dl backend: pip install -U youtube-dl
Diagnostic Checklist
 VLC version ≥ 3.0 (newer versions handle metadata better)
 Network connection stable (run speedtest.net)
 Firewall/antivirus not blocking VLC or Streamlink
 Time/date synchronized (SSL/TLS handshakes require correct time)
🤝 Contributing
Contributions are welcome! Please follow these guidelines:

Adding New Stations
Fork the repository
Edit playlists/focus_stations.m3u
Follow existing format:
#EXTINF:-1 group-title="Your Category",Station Name
#EXTVLCOPT:network-caching=3000
https://stream-url.example.com/live
Submit a pull request with stream tested online
Include reason for inclusion (quality, uptime, relevance)
Reporting Broken Streams
Open an issue with:

Station name
Original URL
Error message from VLC
Geographic location (some streams are region-locked)
Suggesting Enhancements
Feature requests for:

New genre categories
Additional media player formats (MPV, Foobar2000)
Web-based playlist editor
Automated monitoring service
📜 License
This project is released under the MIT License. Feel free to use, modify, and distribute for personal or commercial purposes.

See LICENSE for full terms.

🙏 Acknowledgments
Stream Providers
These stations operate independently and generously offer their streams free of charge:

SomaFM — Listener-supported, commercial-free internet radio
Radio France — Public broadcaster with ambient programming
WQXR / KUSC / Klara — Classical music public radio stations
Radio Swiss Jazz — Non-profit continuous jazz broadcasting
I Love Music — European dance and chillout station
Chillhop Music — Independent lo-fi label with livestreams
Lofi Girl / Ambient Worlds — Community-curated YouTube livestreams
Please visit each station's website to support them directly.

📞 Support & Contact
Issue Tracker: GitHub Issues
Discussions: GitHub Discussions
📊 Stats
Total Stations: 22+ curated streams
Genres Covered: 5 (Ambient, Classical, Lo-Fi, Jazz, Upbeat)
🗺️ Roadmap
Feature	Status
Core M3U playlist	✅ Released
Streamlink integration	✅ Released
Auto-validation script	🚧 In Development
Web-based editor	📅 Planned Q1 2026
Discord community bot	📅 Planned Q2 2026
"Music is the universal language of mankind." — Henry Wadsworth Longfellow

Happy focusing! 🎧✨
