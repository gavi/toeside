# Toeside

Ride a longboard down real roads by San Francisco Bay and in Rio de Janeiro, in your browser: **[gavi.github.io/toeside](https://gavi.github.io/toeside/)**

- **Under the Golden Gate:** Conzelman Road, Marin Headlands. 1.2 miles, 455 feet down.
- **Twin Peaks:** from the top of San Francisco to Clayton Street. 1.1 miles, 485 feet down.
- **Hyde Street:** Russian Hill to the bay. 0.7 miles, 21% at its steepest.
- **Vidigal:** Avenida Presidente João Goulart, Rio de Janeiro, down the hill to the sea road. 1.1 miles, 585 feet down.


- **Phone:** hold it sideways, level and tipped back about halfway. Lean it left and right to steer, forward to tuck, back to brake with one foot, and hold Slide on the right to slide. If you hold it another way, press the round button beside Pause: that way is straight from then on. Or choose Thumb and steer without tilting.
- **Computer:** arrow keys to steer, tuck and brake, Space to slide. Enter presses the orange button, M turns all sound off and on, N changes the music.
- **Music:** off until you choose it, with the note button beside Pause or in the settings.
- **Map:** the whole road at the top right, and how far it still is. Turn it off in the settings.

Cars come up the hill in the left lane, so stay right of the line. Fast bends need a slide.

## Race a friend

Tap **Race**, open a room and send the link. Up to four can ride down the same road at the same time. Keep the page open while your friends join; whoever opened the room starts the race.

The browsers find each other through [PeerJS](https://peerjs.com) Cloud and then talk directly (WebRTC), so the others in a room can see your IP address: invite people you know. If your networks do not allow that, a relay of ours on Cloudflare passes the words on and keeps nothing. No account, camera or microphone is needed.

## Where the roads come from

Where the roads run and how steep they are is public survey data. The houses' colors and fronts, plants, cars, signs and light are ours; the streets do not look like this in life.

San Francisco Bay:

- Heights: U.S. Geological Survey, 3D Elevation Program
- Road lines: U.S. Census Bureau TIGER/Line, from The National Map (USGS)
- Streets, buildings and street trees: City and County of San Francisco, DataSF
- Where trees stand: USDA aerial photography (NAIP)

Rio de Janeiro:

- Heights, streets, buildings, map sheets and where trees stand: Prefeitura da Cidade do Rio de Janeiro, Instituto Pereira Passos ([data.rio](https://www.data.rio)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed for this game
- Hills across the bay: NASA, Shuttle Radar Topography Mission

## Music

Three tracks their makers gave away under [CC0](https://creativecommons.org/publicdomain/zero/1.0/):

- [Windows Down](https://freemusicarchive.org/music/holiznacc0/lazy-summer-lofi-1/windows-downmp3/) by HoliznaCC0
- [Final Hour](https://opengameart.org/content/final-hour) by isaiah658
- [Bossa Town](https://opengameart.org/content/bossa-town) by KarateStudios

All other sound is made by the game while you ride.

Inspired by Brandon Galang's Low Sun; none of its code, art or sound is used. Drawn with [three.js](https://threejs.org), connected with [PeerJS](https://peerjs.com) (both MIT license; see [licenses.txt](licenses.txt)).

This repository holds the finished game as it is served, not its source.

A game by [ObjectGraph](https://objectgraph.com).
