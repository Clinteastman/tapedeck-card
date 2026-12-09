# Tape Deck card

A Home Assistant dashboard card that shows any media player as a cassette tape, drawn the way the
[Tape Deck](https://github.com/Clinteastman/brick-tapedeck) app draws it.

![The card playing a song](docs/card.png)

- A real cassette shell, picked from eight.
- A worn paper label with the song, the artist and album, and the cover.
- Reels that turn while it plays and stop when it pauses. The emptier reel turns faster.
- Tape that moves from one reel to the other as the song goes on.
- Previous, play/pause, next, a seek bar, and a volume slider with mute.

It works with any `media_player`: Music Assistant, Sonos, Spotify, Cast, an AV receiver and so on. Buttons a
player cannot use are greyed out.

## Install

### Marketplace (Home Assistant 2026.11 or later)

[![Open the Tape Deck card in the Marketplace of your Home Assistant.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Clinteastman&repository=tapedeck-card&category=plugin)

1. Press the button, pick your Home Assistant, and press **Add** to add the repository.
   The Marketplace may ask you to connect a GitHub account first.
2. Download **Tape Deck card**.
3. Reload the browser.

### HACS (older Home Assistant)

[![Open the Tape Deck card in HACS on your Home Assistant.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Clinteastman&repository=tapedeck-card&category=plugin)

1. Press the button, or in HACS open the menu, pick **Custom repositories**, and add
   `https://github.com/Clinteastman/tapedeck-card` as a **Dashboard** repository.
2. Find **Tape Deck card** and download it.
3. Reload the browser.

### By hand

1. Copy the whole `dist` folder from the [latest release](https://github.com/Clinteastman/tapedeck-card/releases)
   to `/config/www/tapedeck-card/` (the `art` folder must sit next to `tapedeck-card.js`).
2. In **Settings > Dashboards > Resources**, add `/local/tapedeck-card/tapedeck-card.js` as a
   **JavaScript module**. This button opens that page:

   [![Open the dashboard resources of your Home Assistant.](https://my.home-assistant.io/badges/lovelace_resources.svg)](https://my.home-assistant.io/redirect/lovelace_resources/)
3. Reload the browser.

## Use

Add the card from the card picker (search for **Tape Deck**) and fill in the form, or write it in YAML:

```yaml
type: custom:tapedeck-card
entity: media_player.living_room
```

| Option | What it does | Default |
| --- | --- | --- |
| `entity` | The player to show and control. | (needed) |
| `shell` | Which tape: `black-matte`, `black-ribbed`, `navy`, `black`, `grey`, `slate`, `white` or `red`. | `black-matte` |
| `name` | The name shown under **Speaker**. | the player's name |
| `volume_entity` | Another player for the volume slider and mute of `entity`, such as the amplifier the player goes through. | `entity` |
| `player_picker` | Tap the **Speaker** name to switch the card to another player. The card remembers your pick on that browser. Set `false` to fix it on `entity`. | `true` |
| `players` | The players the picker offers. | every player that is online |
| `art` | A web address for the picture folder, if you serve the pictures yourself. | see below |

![The eight tapes](docs/shells.png)

## The pictures

The card looks for its pictures in the `art` folder next to `tapedeck-card.js`. If they are not there (for
example when the card is pasted in as inline code), it loads them from this repo's release on jsDelivr.

## Credits and licence

The code is under the MIT licence (see `LICENSE`). Where the pictures come from is in `NOTICE`.

The see-through shells from the Tape Deck app are not in the card yet: they need its glass effect, which is a
lot more work in a browser.
