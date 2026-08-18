# Getting started

Python 3.11 or newer, three dependencies, no build step, no database.

```bash
git clone https://github.com/andreaderuvo/panoptes
cd panoptes
pip install -r requirements.txt
python3 -m app.main
```

The first run writes `~/.config/panoptes/config.yaml` with a fresh random token, at mode
600, and prints the URL to open. Add your machines to it and restart.

```
  panoptes 0.0.1 · 3 machine(s) · accepts announcements

  open    http://127.0.0.1:8070/?token=…
          (panoptes --qr prints a code to photograph)
```

Useful flags:

| | |
|---|---|
| `--config PATH` | somewhere other than the default |
| `--listen HOST:PORT` | default `127.0.0.1:8070` |
| `--qr` | print the URL as a QR code too, one per address it answers on |
| `--listen HOST:PORT` | override the config for this run — usually because a port is taken |

To keep it running, a user unit is enough — and `loginctl enable-linger` so it survives your
logging out:

```ini
# ~/.config/systemd/user/panoptes.service
[Unit]
Description=Panoptes
[Service]
ExecStart=/usr/bin/python3 -m app.main
WorkingDirectory=%h/panoptes
Restart=on-failure
[Install]
WantedBy=default.target
```

```bash
systemctl --user enable --now panoptes
sudo loginctl enable-linger "$USER"
```

### Seeing it without any machines

There is a demo board that invents six of them, so you can look at the thing before wiring
anything up. It is also where every picture in this README comes from — a screenshot of a
real board publishes hostnames, ports and session names, and a made-up one stays identical
between releases, so a retaken picture shows the change and nothing else.

```bash
python3 scripts/demo.py        # a board on 127.0.0.1:8770, six machines that do not exist
```
