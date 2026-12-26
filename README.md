# Lantern Rush · 灯笼夜市

An original co-op cooking game: play alone, or online with up to four people. Two lantern spirits run a night-market stall: prep, cook, plate and serve before customers leave, and keep your flames lit.

## Run it

Open `index.html` in a browser. There is nothing to build or install. The fonts load from Google Fonts, with system fonts as a fallback.

## Play online

1. Choose **Play online**, then **Create a room**.
2. Send the invite link, or read out the six-character room code. Up to four people can play, each on their own phone or computer.
3. The host picks a stall. Friends can also join part-way through, and a spirit whose player leaves can be used by the host.

The host's browser runs the game, so the host needs to keep the page open. Messages travel through free public MQTT relays (EMQX, HiveMQ or Mosquitto). They carry only game moves, with no names or accounts, and the relays offer no uptime guarantee.

## Controls

- **Touch or mouse:** tap a station to go there and use it. When playing alone, tap the other spirit to switch.
- **Keyboard:** arrows or W A S D to move, Space to use, Q to switch, P to pause.
- **Game controller:** stick or D-pad to move, bottom button to use, left button to switch.

## Features

- Eight stalls with sinking planks, gusts, bell-operated paper doors, mist and rain
- Live lantern light: the brighter a spirit's flame, the further it lights the stall. Spirits standing side by side share flame
- Eight dishes, a recipe guide before each stall, and customers whose mood changes as they wait
- Streak bonus for serving without a mistake
- Normal and Relaxed difficulty
- English and Simplified Chinese, in portrait and landscape
- Original music, played live with Web Audio
- Best scores and settings saved in the browser

## Credits

Online play uses [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.4 (MIT licence, included in `mqtt.min.js`).
