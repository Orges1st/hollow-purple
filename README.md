# 🟣 Hollow Purple

Control blue and red energy with your hands, and fuse them in front of your webcam.

**▶ Live demo:** https://YOUR-USERNAME.github.io/hollow-purple/

## How to play
1. Click **Activate Camera** and allow access.
2. Point with your right index finger (blue) and left index finger (red).
3. Touch your index fingertips together to create Hollow Purple.
4. Keep pointing, press your thumb to your middle finger, then flick to fire.

If the colors are on the wrong hands, press **Swap colors**. Good lighting helps tracking.

## Run locally
```bash
python -m http.server 8000
```
Then open http://localhost:8000

## Tech
Single HTML file: Three.js, WebGL shaders and MediaPipe Hand Landmarker, loaded from CDNs. Video is processed in your browser and isn't uploaded by this app.

## Disclaimer
Unofficial fan project inspired by *Jujutsu Kaisen*. Not affiliated with or endorsed by its creators or publishers.