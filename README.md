# Lantern Rush · 灯笼夜市

An original co-op cooking game: play alone, or online with up to four people. Two lantern spirits run a night-market stall: prep, cook, plate and serve before customers leave, and keep your flames lit.

## Run it

Open `index.html` in a browser. There is nothing to build or install. The fonts load from Google Fonts, with system fonts as a fallback.

## Play online

1. Choose **Play online**, then **Create a room**.
2. Send the invite link, or read out the six-character room code. Up to four people can play, each on their own phone or computer.
3. The host picks a stall. Friends can also join part-way through, and a spirit whose player leaves can be used by the host.

The host's browser runs the game, so the host needs to keep the page open. Messages travel through free public MQTT relays (EMQX or HiveMQ), which offer no uptime guarantee. They are encrypted (AES-GCM) with a key made from the room code, so the relay sees neither the code nor the game. The host can remove a player from the room.

### Talking to each other

- **Picture calls:** tap a picture such as dough, help or serve. A bubble appears over your spirit, and each friend hears the call in the language chosen on their device (Chinese, English or French). No microphone is needed.
- **Live voice:** off until a grown-up turns it on in **Grown-ups**. Sound goes directly between the players' devices with WebRTC, encrypted, and is never recorded. Connecting directly means the devices learn each other's network addresses, so share room codes only with people you know. There is no TURN server, so some networks cannot connect; picture calls still work there. Players in the same room should leave voice off to avoid echoes.

## Controls

- **Touch or mouse:** tap a station to go there and use it. When playing alone, tap the other spirit to switch.
- **Keyboard:** arrows or W A S D to move, Space to use, Q to switch, P to pause.
- **Game controller:** stick or D-pad to move, bottom button to use, left button to switch.

## Features

- Fourteen stalls with sinking planks, gusts, paper doors, mist, rain, snow, moon rings and Mochi the cloud bunny
- Twelve dishes, a recipe guide before each stall, moody customers and golden double-pay orders
- Live lantern light; spirits standing side by side share flame
- Dress-up hats bought with coins from playing and learning
- English and Simplified Chinese, in portrait and landscape
- Original art, and original music played live with Web Audio

## Learning

- **Firefly school:** a short lesson opens the next stall. The Grade 4 level has word cards in Chinese, English, French and Spanish, plus French and English language arts, beginner Spanish, Chinese, maths and Canadian social studies. Maths and social studies can be asked in French. Three other age levels cover words, maths and science. A wrong answer is explained and comes back later, with no penalty.
- **Times tables:** when the clock runs out, three right answers give 30 more seconds, once per round. When the day's play time is used up, eight right answers give five more minutes, up to twenty a day.
- **Grown-ups:** behind a multiplication question, choose the age level, subjects, number of questions and daily minutes, turn lessons off, or open every stall.

- **Kindergarten:** spoken questions with pictures, letters and numbers to tap, in Chinese, English and French, plus counting. Little chef mode has no burning, patient customers and an arrow that shows every next step.

## Players and devices

Each player has their own stars, coins, hats, lessons and daily time. Progress stays in the browser unless a grown-up makes a **family code**. Devices with the same code then share the players: the save is encrypted on the device (AES-GCM, with a key derived from the code) before it passes through the public relays, and saves made on two devices are added together. The relays may drop their copy at any time, but every device keeps a full one and sends it again. Keep the code private: anyone who has it can read and change the players.

## Credits

Online play uses [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.4 (MIT licence, included in `mqtt.min.js`).
