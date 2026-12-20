# LocalServer

Local file-sharing server with a desktop UI. Drop a file in through the browser, double-click
its name in the menu, and the share link's on your clipboard — a Cloudflare tunnel makes it
reachable from outside your network without exposing anything else on it.

Flask handles uploads and downloads under random IDs, a background thread watches the tunnel
URL and keeps a live log of who's grabbed what. Uploading, deleting, and the file list all stay
localhost-only — only the share/download/preview links actually go out over the tunnel.

**Setup** — expects to live at `C:\LocalServer` (a couple paths are hardcoded in
`menu_app.py`/`tray_app.py` — edit those two lines if you move it). Install
[cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/),
then:

```bash
pip install flask requests pyperclip plyer customtkinter psutil pystray pillow
python menu_app.py
```

Click Start Server, then Upload Files to open the browser page. There's also an optional
right-click "Share to My Server" context menu (`python context_menu.py --install`).
