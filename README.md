# LocalServer

A local file-sharing server with a desktop UI. You drop a file in through the browser,
double-click its name in the menu, and the share link is already on your clipboard. A Cloudflare
tunnel is what actually makes that link reachable from outside your own network, without opening
anything else up.

Under the hood it's a small Flask app handling uploads and downloads under random IDs, with a
background thread watching the tunnel and keeping a live log of who grabbed what. Uploading,
deleting, and the file list all stay localhost only. Only the share, download, and preview links
go out over the tunnel.

It expects to live at `C:\LocalServer`. A couple paths are hardcoded in `menu_app.py` and
`tray_app.py`, so edit those two lines if you move it somewhere else. Install
[cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
first, then:

```bash
pip install flask requests pyperclip plyer customtkinter psutil pystray pillow
python menu_app.py
```

Click Start Server, then Upload Files to open the browser page. There's also an optional
right-click "Share to My Server" context menu, installed with `python context_menu.py --install`.
