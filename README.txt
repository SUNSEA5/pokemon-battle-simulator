Pokemon Battle Simulator - BGM Pack

1) Install
- Unzip this package.
- Upload/commit index.html and the whole audio/ folder to the repository root.
- Keep favicon.png, favicon.ico, apple-touch-icon.png and cries/README.txt alongside index.html.
- Do not rename the audio files or folders: the simulator uses the relative paths below.

2) Screen music
- Team Builder: DP - Route 209 (audio/bgm/builder/dp209_road.mp3)
- Team Preview / Selection: SV - Final Boss (audio/bgm/selection/sv_final_boss.mp3)
- Battle: choose one of four tracks from the sound settings before battle, or from the BGM selector in the battle command panel.

3) Battle playlist
- WCS2017
- Battle! Calamity Pokemon
- PJCS2026
- Battle! Cynthia
The selected battle track loops while the battle screen is active. Returning to the builder switches back to the DP theme.

4) Settings
- BGM volume is controlled separately from SE and Pokemon cries.
- The selected battle track is saved in the browser's localStorage.
- Browsers may block autoplay until the first click/key press; the game retries after the first user gesture.

5) Audio files
- User-provided MP3 tracks are retained in full duration and re-encoded to 112 kbps stereo MP3 to reduce download and repository size.
- All BGM paths are relative to index.html, so they work under GitHub Pages subpaths.
