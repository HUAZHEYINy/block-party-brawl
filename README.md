# 狂扁好友 · Block Party Brawl

A 1v1 cartoon street brawler for two friends. Open the page, press **Create online match**, and send the link to a friend. No account needed.

- Online play sends moves through two free public MQTT relays (EMQX and HiveMQ) over secure WebSockets, so it works behind home routers and mobile networks. When the two networks allow it, the game also opens a direct WebRTC link for lower lag; whichever copy of each update arrives first is used.
- "Look from photo" picks your fighter's colours from a photo inside your browser; the photo is never uploaded.
