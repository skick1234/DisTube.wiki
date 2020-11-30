## DisTube Frequently Asked Questions
Open an issue or contact [DisTube Support Server](https://discord.gg/feaDd9h) if this doesn't help you solve your problem.

<details>
<summary><strong>FFmpeg/avconv not found</strong></summary>

> **Do NOT install `FFmpeg` package.** Uninstall it if installed.

You need to install FFmpeg first.

**Solution 1**: Install FFmpeg on: [Windows](http://blog.gregzaal.com/how-to-install-ffmpeg-on-windows/) - [Linux (Ubuntu, Mint,...)](https://www.tecmint.com/install-ffmpeg-in-linux/)

**Solution 2**: Install `ffmpeg-static` package

```npm
npm install ffmpeg-static
```
</details>


<details>
<summary><strong>RangeError: Source is too large</strong></summary>

It caused by using `opusscript` package.

**Solution**: Uninstall it and install `@discordjs/opus` package.

```
npm uninstall opusscript
npm install @discordjs/opus
```
</details>


<details>
<summary><strong>Error: Status code: 429</strong></summary>

It caused by requesting YouTube videos too fast.

**Solution**: Use `youtubeCookie` options ([Documentation](https://distube.js.org/global.html#DisTubeOptions)).

**__Note__**:
- You have to sign in before getting the cookie.
- Your bot IP might be restricted by YouTube when 429 happened.
You have to wait for a few hours to have your bot works with added cookies

```js
const client = Discord.Client()
const DisTube = require('distube')
client.DisTube = new DisTube(client, {
  // You can read how to get it in the documentation
  youtubeCookie: '<Your YouTube Cookie>'
})
```
</details>


<details>
<summary><strong>Error: Cookie header used in request, but...</strong></summary>

Your cookie in DisTubeOptions is not valid.

If you use `document.cookie`, it cannot return some HttpOnly cookies are sent with the request.

**Solution**: Read the [documentation](https://distube.js.org/global.html#DisTubeOptions) to know how to get it correctly.
</details>


<details>
<summary><strong>Error: VOICE_CONNECTION_TIMEOUT</strong></summary>

It caused by your hosting/VPS network

**Solution**: If you are using free hosting, I recommend to change to the host below or use a paid service :>
</details>


<details>
<summary><strong>Recommended Free Bot Hosting</strong></summary>

My recommended free service to host a Discord Bot stably: [Idley](https://discord.gg/QW4v28HYuF)

Install `skick1234/opus` if you cannot install `@discordjs/opus` *(Only for this host)*

You don't need to install FFmpeg on this host because it's pre-installed.

_Join Discord servers to gain more free resources._

| CPU         | RAM         | Disk         | Max Bots  | Database  | Port      |
|-------------|-------------|--------------|-----------|-----------|-----------|
| 85% per bot | 2GB or more | 5 GB or more | 2 or more | 2 or more | 2 or more |

</details>


<details>
<summary><strong>Budget VPS Hosting</strong></summary>

Powerful, Scalable, VPS hosting at an extremely affordable price!

[**Order Now!**](https://billing.witherhosting.com/aff.php?aff=69)

> Use code `BF2020` for **50% off** _(Expired in 27/1/2021)_

| Plan         | CPU     | RAM  | SSD    | Uplink  | Price (US$) |
|--------------|---------|------|--------|---------|-------------|
| Starter      | 2 vCore | 2 GB | 15 GB  | 1 Gbps  | **~~3.50$~~ $1.75** |
| Basic        | 4 vCore | 4 GB | 32 GB  | 1 Gbps  | **~~6.00$~~ $3.00** |
| Professional | 6 vCore | 6 GB | 64 GB  | 1 Gbps  | **~~8.50$~~ $4.25** |
| Large        | 8 vCore | 8 GB | 100 GB | 10 Gbps | **~~13.5$~~ $6.75** |

Besides, this hosing provides many other plans.
* **Minecraft Hosting** from **US.75** for **1 vCore** and **1 GB RAM**.
* **Ryzen 7 3700X @4.0/4.4 GHz VPS** from **US$2.50** for **1 vCore** and **2 GB RAM**.

</details>