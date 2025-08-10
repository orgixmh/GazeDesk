# GazeDesk

**Control your desktop from a phone in a Cardboard viewer.**  
GazeDesk renders an MJPEG stream in stereo (SBS), adds a WebXR/DeviceOrientation head-cursor with a gaze-activated menu, and gives you fine control over zoom, IPD, SBS size/shift, and more. Includes a tiny HTTPS proxy so you can stream the desktop to your phone without CORS drama.

https demo video: _coming soon_ 

---

## Features

- **Head-cursor** (WebXR inline or DeviceOrientation fallback)  
- **Gaze UI** (look down to reveal, dwell to click) with haptic feedback
- **SBS / Flat** auto-detect, plus manual override
- **SBS tuning**: size and inward shift to match big-screen phones
- **Zoom/Pan/IPD**, relative/absolute Y-mode, pitch-flip
- **Recenter** (2-second countdown, haptics)
- **Wake lock** (keeps the phone screen on), fullscreen helpers
- **LocalStorage** for persistent settings
- **Zero-CORS streaming** via included Python HTTPS MJPEG proxy
- (Optional) **Chromium extension** to force “inline XR” on sites that hide the Cardboard/VR button

---

## How it works

1. A GStreamer pipeline (`ximagesrc → jpegenc → multipartmux → tcpserversink`) sends desktop frames to a local TCP port.  
2. A tiny Python HTTPS server proxies that TCP MJPEG stream at `https://<host>:8443/mjpg` and serves the viewer web app.
3. On the phone, the viewer uses WebXR/DeviceOrientation to move a **head-cursor** that drives a gaze menu and pans the video.

---

## Quick Start

### 1) Stream your desktop with GStreamer (Linux)
```bash
# Install: sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good
gst-launch-1.0 \
  ximagesrc use-damage=0 show-pointer=true ! \
  video/x-raw,framerate=30/1 ! \
  videoconvert ! \
  jpegenc quality=80 ! \
  multipartmux boundary=frame ! \
  tcpserversink host=127.0.0.1 port=9090
```

### 2) Run the HTTPS proxy

This repo includes server/https_mjpg_proxy.py (serves viewer.html and proxies /mjpg).
You need a cert. The easiest dev way:

# Create a local CA (once)
```bash
mkdir -p devcert && cd devcert
openssl genrsa -out ca.key 4096
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 -out ca.crt -subj "/CN=GazeDesk Dev CA"
```

# Make a server key/cert for your hostname (e.g., h3xac0r3 or h3xac0r3.local)
```bash
openssl genrsa -out server.key 2048
cat > server.cnf <<EOF
[req]
distinguished_name=req
[req_ext]
subjectAltName=@alt_names
[alt_names]
DNS.1=h3xac0r3
DNS.2=h3xac0r3.local
EOF
openssl req -new -key server.key -out server.csr -subj "/CN=h3xac0r3" -reqexts req_ext -config server.cnf
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt \
  -days 825 -sha256 -extfile server.cnf -extensions req_ext
cat server.crt server.key > fullchain.pem  # what the server script expects
```

# Run the server:

```bash
# From repo root
python3 server/https_mjpg_proxy.py --host 0.0.0.0 --port 8443 \
  --tcp-host 127.0.0.1 --tcp-port 9090 \
  --cert server/fullchain.pem --key server/server.key
```

# Open https://h3xac0r3:8443 (or your hostname) on your Android Chrome device.

Android trust tip: To avoid “Not secure,” install devcert/ca.crt in Settings → Security → Encryption & credentials → Install from SD card → CA certificate (wording varies by OEM). This lets Chrome trust your local cert.

### 3) Use it
Tap Start (Tracking) → the app goes fullscreen, asks XR permissions, enables wake lock.

Look down to reveal MENU. Dwell 2s to click.

Expert page has extra toggles (Debug HUD, tracking mode, etc.).

### Controls & Defaults
Mapping: X = pitch (absolute), Y = yaw (inverted relative)

### Defaults:
zoom=1.70, ipd=0.064, sbsSize=0.92, sbsShift=0.210
gainX=0.60, curveX=0.15, limitX=0.35
modeY="relative", gainY=0.35, curveY=0.35, limitY=0.50, speedY=2.50

Recenter: hides the menu, counts down 2s with haptics, then captures a new baseline.

Wake lock: on by default (can be toggled in Expert).

SBS tuning: “SBS Size” shrinks each eye; “SBS Shift” moves both eyes inward to help fuse on big phones.

# Optional: Chromium “Inline XR shim” extension
Some video sites hide the Cardboard/VR button unless they detect a mobile XR-capable device. This repo ships a tiny dev extension that:

- Spoofs mobile UA + touch
- Exposes navigator.xr.isSessionSupported('inline') and a minimal fake XR session
- Streams DeviceOrientation as pose so cardboard buttons light up

Load it unpacked:

chrome://extensions → Developer mode → Load unpacked → select ext/inline-xr-shim/

Refresh the target site and/or open the viewer.

#Folder layout
```bash
/viewer/              # index.html (the VR viewer)
/server/
  https_mjpg_proxy.py # HTTPS static + /mjpg TCP proxy
  fullchain.pem       # your TLS cert (not in git)
  server.key          # your TLS key  (not in git)
/ext/inline-xr-shim/  # optional dev extension to force inline XR
/devcert/             # scripts/notes for local CA + certs (gitignored)
```


# Known issues
- Brave may block WebXR without user gestures; use Chrome for first tests.
- If wake lock is denied, the app falls back to a hidden looping video to keep the screen on (needs a prior tap).
- Desktop capture framerate/latency depends on your GStreamer caps and Wi-Fi.

# Roadmap
- Optional WebRTC/H.264 pipeline for lower latency
- BLE/OTG gamepad mapping
- Desktop mouse/keyboard bridge via WebSocket

# License
MIT
