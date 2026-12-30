# Get Hearth

**[Download Hearth.zip](https://github.com/dharmon96/hearth-updates/releases/latest/download/Hearth.zip)**, unzip it, and follow the steps below.

Hearth is a home streaming server. It runs on one computer in your house and streams to your TVs (Fire TV, Google TV,
Android TV), phones and browsers. It plays your own movie and TV folders, and titles from the streaming sources you
connect to it (for example a Real-Debrid account and your Stremio addons).

"Start here.html" in this folder is the same guide with copy buttons.

## What you need

- **A computer that stays on** (Windows, Mac or Linux), on the same home network as your TVs, with about 5 GB free.
- **Docker** on it (free for home use):
  - Windows or Mac: [Docker Desktop](https://www.docker.com/products/docker-desktop/). Install it, restart, and open
    it once. You don't need a Docker account.
  - Linux: [Docker Engine](https://docs.docker.com/engine/install/) with the compose plugin.
- Optional: a **Real-Debrid** account (for fast, cached streams). Your API token is at
  <https://real-debrid.com/apitoken>.
- Optional: a free **TMDB** API key for richer artwork and details (<https://www.themoviedb.org/settings/api>).

## 1. Start Hearth

First unzip the whole folder somewhere it can stay, e.g. `C:\hearth` or a `hearth` folder in your home folder. Then:

- **Windows:** double-click **Start Hearth** (`Start Hearth.bat`). If Windows says it "protected your PC", choose
  *More info → Run anyway*.
- **Mac:** open the *Terminal* app, type `bash ` (with a space after it), drag the file `start-hearth.sh` into the
  window and press Return.
- **Linux:** in a terminal in this folder, run `bash start-hearth.sh` (or `sudo bash start-hearth.sh` if Docker needs
  the administrator).

It asks where your movies and TV shows are (drag the folder in, or just press Enter), works out the rest, and opens
Hearth in your browser. The first time takes 5 to 15 minutes. **Write down the address it shows** for phones and TVs,
for example `http://192.168.1.50:7777`.

If Windows asks whether Docker may use the network, allow it on *Private* networks.

**So it's always there:** in Docker Desktop turn on *Settings → General → Start Docker Desktop when you sign in to your
computer*, and set the computer not to sleep. Hearth then starts by itself.

## 2. Set it up (in a browser)

The setup steps walk you through:

- **Your account:** the owner username and password. You can add family profiles too, including kids profiles
  that only see family titles.
- **Folders:** the ones you chose are called `/media/Movies` and `/media/Shows` here. Type those, not where they are
  on your computer.
- **Streaming sources (quick setup):**
  - **Real-Debrid:** paste your API token and press *Check*.
  - **Addons:** either sign in with your Stremio account to bring over the addons you already use, or paste addon
    links (the `manifest.json` link from an addon's configure page). Your Stremio password is used once to read
    your addon list and is not saved.

You can change all of this later in the dashboard (profile menu → *Server dashboard*).

## 3. Put the app on your TVs

**Fire TV:** (Some new sticks can't install apps like this: the **Fire TV Stick 4K Select** and the newer **Fire TV Stick
HD** run Amazon's Vega system. The 4K Plus, 4K Max and Fire TV televisions are fine, and so is Google TV.)

1. Install the free **Downloader** app from the Amazon Appstore.
2. Allow it to install apps: *Settings → My Fire TV → Developer options → Install unknown apps → Downloader → On*.
   - If there's no *Developer options*, go to *Settings → My Fire TV → About* and press OK on the device name 7 times.
3. In Downloader, enter your Hearth address with `/tv` after it (for example `http://192.168.1.50:7777/tv`) and
   install.

**Google TV / Android TV:** do the same with the **Downloader** app from the Play Store. Alternatively, copy
`apk/hearth-tv.apk` to the TV and open it with a file manager.

When the app opens it looks for Hearth on your Wi-Fi. If it doesn't find it, type the address. It shows a code: approve
it from your phone or computer.

**Phones, tablets and computers:** open the Hearth address in the browser. On a phone you can use *Add to Home
Screen* to make it an app.

## Updating

Hearth updates itself while nobody is using it, and your TVs update their app by themselves. Now and then an update
needs a new copy of this folder (the dashboard says so):

1. Unzip the new version **into this same folder** and choose *Replace*. Your `data` folder and your choices (`.env`)
   aren't in the zip, so they stay.
2. Start Hearth again, the same way as in step 1.

If you once edited `docker-compose.yml` by hand, the new one replaces it: the start file asks for your movie and TV
folders again. Anything else you had added there goes in `docker-compose.override.yml` (see below).

## Away from home

Use [Tailscale](https://tailscale.com/download) (free for personal use): install it on the Hearth computer and on your
phone or laptop, and sign in to the same account on both. Then open `http://<the computer's Tailscale address>:7777`.

**Don't forward port 7777 on your router.** The connection isn't encrypted, so your password could be read on the way,
and on Windows and Mac Docker makes visitors from the internet look like they're in your home.

## If something isn't right

- **Other devices can't open the address:** check they're on the same Wi-Fi (not a guest network). On Windows, set your
  Wi-Fi to *Private* (*Settings → Network & internet → Wi-Fi → your network*). On Linux with a firewall, allow port
  7777 (`sudo ufw allow 7777`).
- **It worked, and now the address doesn't:** your router gave the computer a new one. Start Hearth again to see it. To
  keep the same address for good, reserve it for this computer in your router's settings.
- **Choose your movie and TV folders again:** Windows: in this folder, type `cmd` in the address bar, press Enter and run
  `"Start Hearth.bat" -Folders`. Mac and Linux: `bash start-hearth.sh --folders`.
- **See what Hearth is doing:** in Docker Desktop, click the *hearth* container, or run `docker compose logs hearth`
  in this folder.

## Ideas and problems

Anyone in the house can send an idea or report a problem from **Settings → Request a feature or report a problem**
(on the TV or in the browser). It goes to whoever gave you this copy of Hearth, along with a recent log so the
problem can be tracked down (keys and passwords are never included). You can follow what happens to it in the
same place.

If that button isn't there (a copy from the download page doesn't have it), just tell whoever sent you the link.

## Good to know

- Everything Hearth keeps is in the `data` folder next to this file. To back it up, stop Hearth
  (`docker compose stop`), copy the folder, and start it again.
- On Linux, setting Hearth up from outside your home network asks for a setup code, printed in
  `docker compose logs hearth`. From your own Wi-Fi it doesn't.
- Peer-to-peer streaming (torrents, without a debrid service) starts **off**. It can be turned on in the dashboard
  under *Sources*, if that's legal and sensible where you live.
- You are responsible for the sources and addons you add and for what you watch with them.
- Hearth converts video with ffmpeg when a device can't play a file directly. That uses a fair amount of CPU.
- **More folders, or an Intel GPU (Linux):** make a file called `docker-compose.override.yml` in this folder, keep only
  the parts you need, then start Hearth again:

  ```yaml
  services:
    hearth:
      volumes:
        - /path/to/more:/media/More:ro
      devices:
        - /dev/dri:/dev/dri
  ```
