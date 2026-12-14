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

- **Filters** — rule games out before you spin: VR-only or VR-supported, genre, tag, free or paid, release era, never picked before, or skip games picked recently.
- **🥞 Pancake mode** — headset off: include flat (non-VR) games too, so the wheel draws from your whole Steam library. Switch it on in the Library options before loading, or after — it tops the hat up with flat games automatically.
- **Ban list** — ban any game you never want to see again. Search your library to ban games in advance.
- **Reshuffle** — don't like the 8 games on the wheel? Draw a fresh batch.
- **Viewer veto** — streaming? Viewers can veto the winning game (see below).
- **Sound toggle** — an ominous spin sound, on or off, your choice is remembered.
- **Install / View on Steam** — every game on the wheel, and the winner, has buttons to install it or open its Steam store page.
- **History** — the wheel remembers your past picks and vetoes.

Your bans, history and settings are saved in your own browser on your own device. Nothing is uploaded anywhere, and nobody else can see them.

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
