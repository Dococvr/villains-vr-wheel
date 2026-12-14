# The Villain's VR Wheel

**Spin a random VR game from your own Steam library — and play whatever it lands on.**

Made by [Dr Oculus VR](https://www.twitch.tv/droculusvr). No account, no downloads, nothing to install. It runs entirely in your web browser.

## Use it now

👉 **https://dococvr.github.io/villains-vr-wheel/**

That's it. You don't need a GitHub account, and you don't need to understand anything on this page. The link above is the wheel.

## How it works

1. Open the link above.
2. Type in your **Steam vanity name** — that's the name in your Steam profile web address. If your profile link is `steamcommunity.com/id/yourname`, then `yourname` is what you type. It is **not** your display name and **not** the long 17-digit Steam ID number. Pasting your whole profile link works too.
3. Tap **Load my VR library**. Your VR games load onto the wheel.
4. Tap **SPIN**. The wheel picks 8 games at a time and lands on one. Play it — the villain has spoken.

Just want a look first? There's a **"Try it with Dr Oculus's library"** button that loads a ready-made library so you can spin straight away.

## Before you load: make your Steam profile public

The wheel can only see your games if Steam lets it. If loading fails, this is almost always why:

1. Open Steam and go to your profile.
2. Click **Edit Profile**, then **Privacy Settings**.
3. Set **My profile** to **Public**.
4. Set **Game details** to **Public** as well (this is a separate setting — both need to be public).
5. Come back to the wheel and load again.

## Things you can do on the wheel

- **Filters** — rule games out before you spin: genre, tag, free or paid, release era, never picked before, or skip games picked recently.
- **Mix & match categories** — three toggles decide what's in the hat: **VR only** (needs a headset), **VR supported** (flat games with a VR mode), and **Flat (pancake)**. Turn on any combination — even all three for your whole library. Each toggle shows how many of your games it covers. At least one always stays on.
- **Your own Steam API key (optional)** — the deluxe load: your *entire* library in one go, plus playtime filters (unplayed-only, or "barely touched"). Open the "Use your own Steam API key" box on the page for step-by-step instructions. Your key stays in your own browser and is only ever sent to Steam itself; it's only remembered on your device if you tick the box. (Steam won't let web pages read its API directly, so there's one quick copy-and-paste step — the page walks you through it.)
- **Ban list** — ban any game you never want to see again. Search your library to ban games in advance.
- **Reshuffle** — don't like the 8 games on the wheel? Draw a fresh batch.
- **Viewer veto** — streaming? Viewers can veto the winning game (see below).
- **Sound toggle** — an ominous spin sound, on or off, your choice is remembered.
- **Install / View on Steam** — every game on the wheel, and the winner, has buttons to install it or open its Steam store page.
- **History** — the wheel remembers your past picks and vetoes.

Your bans, history and settings are saved in your own browser on your own device. Nothing is uploaded anywhere, and nobody else can see them. If you use the API-key load and tick "Remember my key", the key is saved in your browser on that device only — use the "Forget my key" button to remove it.

## About the Steam API key option: storage and risks

The API key is optional — the vanity-name load, manual import and demo library all work without one. If you do use it, here is exactly what happens:

- **Where your key goes:** only from your browser to Steam itself (`api.steampowered.com`). Steam doesn't let web pages read its API directly, so the page builds you a personal Steam link to open, copy and paste back. No middleman or proxy ever sees your key. That link contains your key, so don't share or screenshot it, and note it will sit in your browser history like any page you visit. Sorting VR from flat uses the same public list service as the normal load (`steam.cma.dk`) — it gets your vanity name, never your key.
- **What is stored, and who stores it:** only your own browser, on your own device. By default the key is not saved at all — close the page and it's forgotten. If you tick "Remember my key on this device", your browser keeps it until you tap "Forget my key" or clear this site's data in your browser settings. Your ban list, wheel history and toggle choices are also kept in your browser between visits; your game library itself is not stored. This site is a single static page on GitHub Pages with no server or database behind it, so the site owner never receives or stores anyone's key or library.
- **What a Steam API key can and can't do:** it identifies your account to Steam's public API, which reads public information such as owned games and playtime. Your profile and game details must be public for the wheel to read them — "public" means anyone visiting your profile can see your games and playtime. The key cannot log in as you, buy or trade, change settings, or reveal your password or payment details. The risk is smaller but real: anyone holding your key could query your public data and make API calls counting against your key, and abuse could get it revoked. You can revoke or regenerate it any time at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) — the old key stops working straight away.

**Is it safe?** Used as described, yes: the key stays in your browser, only Steam ever receives it, and it can only read public data. Treat it like a credential anyway — never post it publicly — and skip it entirely if you'd rather not; the other loading options work fine.

## For streamers: the Viewer Veto reward

Let chat overrule the wheel with a channel-points reward:

1. In your Twitch dashboard, create a channel-points reward called **Veto the Wheel**.
2. Set the cost to **1,000 points** (or whatever suits your channel) and a **5-minute global cooldown** so chat can't veto every spin.
3. The wheel page has copy buttons for the reward name and description to make this quick.
4. When someone redeems it, type their name in the box on the winner card and press the big **Viewer veto** button. The game gets stamped VETOED, leaves the batch, and the wheel respins the rest. Vetoed games are only skipped for that round — they're not banned.

The wheel can't hear Twitch by itself, so use your usual reward alert (for example ActionBot) to know when someone redeems, then press the button.

## Troubleshooting

- **"Library lookup failed"** — check your profile *and* game details are both public (steps above), and that you typed your vanity name, not your display name or the 17-digit ID. Then try loading again.
- **Only some of my games loaded** — tap **Find more of my games** on the page to keep loading the rest.
- **The wheel looks empty** — your filters might be ruling everything out. Loosen them and spin again.
- **No sound** — check the sound toggle under the wheel is on, and that your device isn't muted. Browsers only allow sound after you've tapped something, so the first spin is the first sound.

## About

The Villain's VR Wheel was built for Dr Oculus VR's Twitch streams, where chat watches Fluffy the dog spin and the villain plays whatever fate decides. Game data comes from your public Steam library. This repository simply hosts the single web page — if you're not a developer, ignore everything except the link at the top.
