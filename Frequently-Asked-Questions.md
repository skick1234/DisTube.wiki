<details open>
  <summary><b>1. Budget VPS Hosting</b></summary>
<br>
Blazingly fast, reliable VMs in 16 global locations at an extremely affordable price!

> Available locations: 🇺🇸 🇳🇱 🇸🇪 🇦🇹 🇳🇴 🇬🇧 🇨🇭 🇭🇰 🇸🇬 🇯🇵 🇦🇺\
> Official DisTube Bot is hosted on this provider in Los Angeles 🇺🇸
​
### [Order Now!](https://skick.xyz/vps)

All plans, even **4$** plan, use the below specification:
- CPU: **AMD EPYC Milan**
- SSD: **Samsung Enterprise NVMe Storage**
- Public Network Port: **10Gbps | 40Gbps** (depends on location)

| CPU<br>vCore | RAM<br>GB | Storage<br>GB | Price<br>US$ |
|:------------:|:---------:|:-------------:|-------------:|
| 1            | 2         | 10            | $4           |
| 2            | 4         | 20            | $6           |
| 2            | 8         | 35            | $9           |
| 4            | 12        | 50            | $12          |
| 6            | 24        | 100           | $22          |
| 8            | 32        | 125           | $29          |
| 8            | 48        | 150           | $39          |
| 12           | 64        | 200           | $49          |
| 16           | 96        | 250           | $69          |

</details>

<details>
  <summary><b>2. FFmpeg/avconv not found</b></summary>
<b>Reason</b>:

- FFmpeg is not installed

**Solution**:

- Install FFmpeg on: [Windows](http://blog.gregzaal.com/how-to-install-ffmpeg-on-windows/) - [Linux (Ubuntu, Mint,...)](https://www.tecmint.com/install-ffmpeg-in-linux/)
  > Download FFmpeg from [this repo](https://github.com/BtbN/FFmpeg-Builds/releases) if the download links are not available

**Note**:
- Do NOT install `ffmpeg` npm package. Uninstall it if installed with `npm uninstall ffmpeg`

</details>

<details>
  <summary><b>3. The song ends instantly without any errors</b> - <b>Error: write EPIPE</b></summary>
<b>Reason</b>:

- This is due to your ffmpeg version is not stable. Mostly due to you are installed `ffmpeg-static`.

**Solution**:

- Uninstall `ffmpeg-static` or your ffmpeg current version and install FFmpeg with the guide above.

> **How to uninstall ffmpeg-static**
> ```
> npm uninstall ffmpeg-static
> npm ci --no-optional
> npm update
> ```
> If it still happens after using this workaround, delete `node_modules` folder and `package-lock.json` file then run `npm install`.\
> It should work when `npm ls ffmpeg-static` returns `(empty)`.

</details>

<details>
  <summary><b>4. Error: Cannot find module '@discordjs/opus'<br/>RangeError: Source is too large<br/>RangeError: offset is out of bounds</b></summary>
<b>Reason</b>:

- `@discordjs/opus` package is not installed, or you installed `node-opus`, `opusscript` package

**Solution**:

- Install `@discordjs/opus` package. Uninstall `node-opus`, `opusscript` if installed
```sh
npm uninstall opusscript node-opus
npm install @discordjs/opus
```

</details>

<details>
  <summary><b>5. Error: Status code: 429 | 403</b></summary>
<b>Reason</b>:

- It is caused by requesting YouTube videos too fast.

**Solution**:

- Use youtubeCookie option ([Guide](https://distube.js.org/#/docs/DisTube/main/general/cookie)).

> You have to sign in before getting the cookie.
> And you may have to wait for YouTube to unblock your IP after getting this error.

</details>

<details>
  <summary><b>6. Sign in to confirm your age</b></summary>
<b>Reason</b>:

- Playing YouTube age-restricted videos

**Solution**:

- Use youtubeCookie option ([Guide](https://distube.js.org/#/docs/DisTube/main/general/cookie)) from an account can play age restricted videos

</details>

<details>
  <summary><b>7. Error: VOICE_CONNECTION_TIMEOUT</b></summary>
<b>Reason</b>:

- It is caused by your hosting/VPS network


**Solution**:

1. Try to join the voice channel with `<DisTube>.voices.join(voiceChannel)` before using `DisTube.play()`.\
You can retry if this function throws the above error.

2. Use a better network service (like the above VPS)

</details>

<details>
  <summary><b>My bot plays a random song after finishing all the queue<br>How to turn off autoplay<br>How to change queue's default properties</b></summary>
<b>Reason</b>:

- Autoplay is on by default.

**Solution**:

- To turn it on/off by a command, use [toggleAutoplay()](https://distube.js.org/#/docs/DisTube/main/class/DisTube?scrollTo=toggleAutoplay).
- To change the queue's default setting, use [initQueue](https://distube.js.org/#/docs/DisTube/main/class/DisTube?scrollTo=e-initQueue) event.

</details>

<!--

<details>
  <summary><b>Title</b></summary>
<b>Reason</b>:

- 

**Solution**:

- 

</details>

-->