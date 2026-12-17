# Gaming Zone Manager, demo

A working demo by [Navera Marketing](https://zeus-shourya.github.io/navera-marketing/), Sonipat, for gaming cafés.
"Pixel Adda", its players, rates and takings are made up.

Live: https://zeus-shourya.github.io/gaming-demo/

## What it does

- **Counter** (`#board`): ten stations (PS5, PC, PS4, Xbox, VR) with live timers. Start a session, add time or
  snacks, take one bill by cash, UPI or card. A station turns red when its time is over.
- **Waiting list** (`#wait`): first come, first served. The screen works out which station each player gets and when.
- **Bookings** (`#book`): refuses a double booking and offers the next free slot.
- **Today** (`#today`): money collected by cash, UPI and card, games against snacks, and a cash drawer check.
- **Rates, games and menu** (`#setup`): all can be changed.
- **Player's page** (`?s=2`, opened from the station QR): time left, snack orders, "30 min more".

## How the phone and the counter talk

The counter's browser holds the data. Each visitor gets a random room, and a scanned phone reaches it through the public
message brokers EMQX and HiveMQ. Only station numbers, times, games and snack numbers are sent, never player names.

This is enough for a demo, not for a real café. A real setup needs its own private server, staff logins and backups.
The demo does not take payments or send WhatsApp messages by itself.

## Run it

One file, no build step: `serve.ps1` or any static server. Data stays in the browser; "Reset demo" starts again.
