# Snake

A small browser Snake game that can be run locally and opened from a phone on the same Wi-Fi network.

This repository is the first test created and pushed through Qyro.

## Run locally

Start a local web server from this repository:

```sh
python3 -m http.server 5173 --bind 0.0.0.0
```

Open the game on the computer at:

```text
http://localhost:5173
```

The Node version of the game in `public/` can be started instead with:

```sh
npm start
```

It also serves on port 5173 and prints the LAN URL to open from a phone.

## Open from a phone

Keep the server running and make sure the computer and phone are on the same Wi-Fi network.

Find the computer's local network IP address:

```sh
ipconfig getifaddr en0
```

If that command prints `192.168.1.25`, open this URL on the phone:

```text
http://192.168.1.25:5173
```

If the page does not load, check that both devices are on the same network and that the computer firewall allows incoming connections for Python.

## Notes

hello Catan night

The reels I saw were genuinely funny.

This repository is a test for Qyro. — 2026-07-06 16:03:56 EDT

Each update is written on a new line with its date and time. — 2026-07-06 16:03:56 EDT

hello chloe
