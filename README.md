# Toeside

Ride a longboard down three real roads around San Francisco, in your browser: **[gavi.github.io/toeside](https://gavi.github.io/toeside/)**

- **Phone:** hold it sideways and lean it to steer, forward to tuck, back to brake with one foot. Hold the right side of the screen to slide. Or choose Thumb and steer without tilting.
- **Computer:** arrow keys to steer, tuck and brake, Space to slide.

Cars come up the hill in the left lane, so stay right of the line. Fast bends need a slide.

## Race a friend

Tap **Race**, open a room and send the link. Up to four can ride down the same road at the same time. Keep the page open while your friends join; whoever opened the room starts the race.

The browsers find each other through [PeerJS](https://peerjs.com) Cloud and then talk directly (WebRTC), so the others in a room can see your IP address: invite people you know. If your networks do not allow that, a relay of ours on Cloudflare passes the words on and keeps nothing. No account, camera or microphone is needed.

## Where the roads come from

- Heights: U.S. Geological Survey, 3D Elevation Program
- Road lines: U.S. Census Bureau TIGER/Line, from The National Map (USGS)
- Streets, buildings and street trees: City and County of San Francisco, DataSF
- Where trees stand: USDA aerial photography (NAIP)

Inspired by Brandon Galang's Low Sun; none of its code, art or sound is used. Drawn with [three.js](https://threejs.org), connected with [PeerJS](https://peerjs.com) (both MIT license; see [licenses.txt](licenses.txt)).

This repository holds the finished game as it is served, not its source.

A game by [ObjectGraph](https://objectgraph.com).
