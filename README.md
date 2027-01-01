<p align="center">
  <img src="images/hero.webp" alt="Hearth on a TV and a phone, under the words: Movie night, from your own house." width="100%">
</p>

<p align="center">
  <a href="https://github.com/dharmon96/hearth-updates/releases/latest/download/Hearth.zip"><img src="images/download.webp" alt="Download Hearth" width="280"></a>
</p>

<p align="center">
  Your family's own streaming service. One computer at home runs it, and every TV, phone and laptop can watch.
</p>

<p align="center">
  <a href="#set-it-up">Set it up</a> &nbsp;·&nbsp;
  <a href="#just-a-tv-no-computer-untested">Just a TV</a> &nbsp;·&nbsp;
  <a href="#what-its-like">What it's like</a> &nbsp;·&nbsp;
  <a href="#watch-away-from-home">Away from home</a> &nbsp;·&nbsp;
  <a href="#if-something-isnt-right">Help</a>
</p>

<img src="images/how.webp" alt="Your movies and shows, and the sources you connect, go through Hearth on one computer to every TV, phone, tablet and laptop." width="100%">

## Before you start

| You need | Good to know |
| --- | --- |
| **A computer that stays on** | No computer? See [Just a TV](#just-a-tv-no-computer-untested). Windows, Mac or Linux, on the same home network as your TVs, with about 5 GB free. |
| **Docker** (free for home use) | [Docker Desktop](https://www.docker.com/products/docker-desktop/) for Windows and Mac: install it, restart, open it once. You don't need a Docker account. On Linux, use [Docker Engine](https://docs.docker.com/engine/install/) with the compose plugin. |
| **A TV that can install apps** | Google TV, Android TV, Fire TV televisions, and most Fire TV Sticks, like the 4K Plus and 4K Max. The **Stick 4K Select** and the newer **Stick HD** can't. |
| **Real-Debrid** (optional) | For streaming beyond your own files. [Get your token](https://real-debrid.com/apitoken). |
| **A TMDB key** (optional) | Free, for richer artwork and details. [Get a key](https://www.themoviedb.org/settings/api). |

## Set it up

<img src="images/step-1.webp" alt="Step 1: Start it on your computer." width="100%">

[**Download Hearth.zip**](https://github.com/dharmon96/hearth-updates/releases/latest/download/Hearth.zip) and unzip it somewhere it can stay. Then:

<details open>
<summary><b>Windows</b></summary>
<br>

Double-click **Start Hearth**. If Windows says it "protected your PC", choose **More info**, then **Run anyway**.
If it asks whether Docker may use the network, allow **Private** networks.

</details>

<details>
<summary><b>Mac</b></summary>
<br>

Open **Terminal**, type `bash ` with a space after it, drag the file `start-hearth.sh` into the window, and press Return.

</details>

<details>
<summary><b>Linux</b></summary>
<br>

In the Hearth folder, run:

```bash
bash start-hearth.sh
```

If Docker needs the administrator, use `sudo bash start-hearth.sh`.

</details>

It asks where your movies and shows are, then opens Hearth in your browser. The first time takes 5 to 15 minutes.

> [!IMPORTANT]
> Write down the address it shows, like `http://192.168.1.50:7777`. Your TVs and phones use it.

<br>

<img src="images/step-2.webp" alt="Step 2: Make it yours." width="100%">

The setup takes about three minutes:

- **Your account.** You're the owner. Add a profile for everyone else, including kids profiles.
- **Your folders.** Hearth calls the ones you chose `/media/Movies` and `/media/Shows`. Use those names here.
- **Your sources.** Paste your Real-Debrid token and press **Check**. Bring your addons over from Stremio, or paste their links.

You can change all of it later: open the profile menu, then **Server dashboard**.

<br>

<img src="images/step-3.webp" alt="Step 3: Put it on the TV." width="100%">

1. Install the free **Downloader** app from your TV's app store.
2. On **Fire TV**, let it install apps: **Settings → My Fire TV → Developer options → Install unknown apps → Downloader → On**.
3. In Downloader, type your Hearth address with `/tv` at the end, like `http://192.168.1.50:7777/tv`, and install.
4. Open Hearth. It finds your computer by itself. Scan the code with your phone to sign in.

> [!TIP]
> **No Developer options on your Fire TV?** Go to **Settings → My Fire TV → About** and press OK on the device name 7 times.

**On phones, tablets and laptops** there's nothing to install: open the Hearth address in the browser. On a phone, **Add to Home Screen** makes it an app.

**Play on a TV from your phone:** open a movie or episode and tap the TV button. It carries on from where you were. If Hearth is closed on the TV, a Fire TV can open it by itself (new and untested); on other TVs, open Hearth and it starts there.

**So it's always there,** turn on **Start Docker Desktop when you sign in** in Docker's settings, and set the computer not to sleep.

## Just a TV, no computer (untested)

<img src="images/solo.webp" alt="New and untested: use Hearth on a TV by itself, with no computer." width="100%">

> [!CAUTION]
> **This is new and untested.** It has only run on a simulated TV so far, not on a real Fire TV or with a full-length movie. Expect rough edges, and tell whoever sent you this link what you find.

You need a [Real-Debrid](https://real-debrid.com) account.

1. Install **Downloader** and let it install apps, as in step 3 above.
2. In Downloader, enter this address and install:
   ```
   github.com/dharmon96/hearth-updates/releases/latest/download/hearth-tv.apk
   ```
3. Open Hearth and choose **Use this TV on its own**.
4. Scan the code with your phone to sign in to Real-Debrid.
5. Choose **Add from my phone** to add the places Hearth should look for streams.

| | Just a TV | With a computer |
| --- | :---: | :---: |
| Stream with Real-Debrid | ✓ | ✓ |
| Your own movies and shows | | ✓ |
| Phones, tablets and laptops | | ✓ |
| Every screen picks up where you stopped | | ✓ |
| Plays files your TV can't handle | | ✓ |
| Updates itself | ✓ | ✓ |

**Adding a computer later:** follow [Set it up](#set-it-up), then on the TV go to **Settings → Add a Hearth server**. If the computer is ever off, the TV keeps working with Real-Debrid and reconnects by itself.

**Updating:** the app looks for a new version by itself. The first time, the TV asks you to allow Hearth to install apps; if Hearth closes when you allow it, open it again and choose **Install**. A newer Google TV installs later updates when you leave Hearth. If you installed version 1.1.70, install it once more from the address above: that one couldn't update itself yet.

## What it's like

<img src="images/tv.webp" alt="Hearth on a TV: the home screen with movies to continue, and a movie's page." width="100%">

<br><br>

<img src="images/phones.webp" alt="Hearth on three phones: home, a movie's page, and the library." width="100%">

<br><br>

<img src="images/family.webp" alt="Profiles for the family, and the holiday look." width="100%">

**On New Year's Eve** there's a countdown channel on Home: fireworks and live weather around the world, the ball drop, and midnight at home. It runs all night, and there's an early midnight for the kids.

## Watch away from home

Use [Tailscale](https://tailscale.com/download), which is free for personal use. Install it on the Hearth computer and on your phone or laptop, and sign in to the same account on both. Then open `http://<the computer's Tailscale address>:7777`.

> [!WARNING]
> Don't forward port 7777 on your router. The connection isn't encrypted, so your password could be read on the way.

## Updates

Hearth updates itself while nobody is watching, and your TVs update their app. Now and then an update needs a fresh copy of the folder, and the dashboard tells you. Download it again, unzip it **into the same folder**, choose **Replace**, and start Hearth. Your settings and history stay.

## If something isn't right

<details>
<summary><b>Other devices can't open the address</b></summary>
<br>

Check they're on the same Wi-Fi, not a guest network. On Windows, set your Wi-Fi to **Private** (**Settings → Network & internet → Wi-Fi → your network**). On Linux with a firewall, allow port 7777: `sudo ufw allow 7777`.

</details>

<details>
<summary><b>It worked, and now the address doesn't</b></summary>
<br>

Your router gave the computer a new address. Start Hearth again to see it. To keep the same one for good, reserve it for this computer in your router's settings.

</details>

<details>
<summary><b>I want to choose my movie and TV folders again</b></summary>
<br>

**Windows:** in the Hearth folder, type `cmd` in the address bar, press Enter, and run `"Start Hearth.bat" -Folders`.<br>
**Mac and Linux:** run `bash start-hearth.sh --folders`.

</details>

<details>
<summary><b>I want to see what Hearth is doing</b></summary>
<br>

In Docker Desktop, click the **hearth** container. Or run `docker compose logs hearth` in the Hearth folder.

</details>

<details>
<summary><b>Backups, more folders and other details</b></summary>
<br>

Everything Hearth keeps is in the `data` folder. To back it up, run `docker compose stop`, copy the folder, and start Hearth again. The `README.md` inside the download covers extra folders, Intel graphics on Linux, and more.

</details>

Still stuck? Tell whoever sent you this link.

---

<p align="center"><sub>
You're responsible for the sources and addons you add and what you watch with them.<br>
The pictures show a demo library of classic movies. Hearth doesn't come with any.
</sub></p>
