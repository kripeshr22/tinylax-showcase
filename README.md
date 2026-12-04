# Tiny LAX

**A small, live model of Los Angeles International Airport that runs in the browser.**

Real aircraft fly in and out over a hand-built miniature of LAX: the terminals, the Theme Building, the SkyLink people mover, LAX-it and the streets around the airport. The aircraft overhead come from live ADS-B data.

*Inspired by [Tiny SFO](https://tinysfo.com), Eliot Hertenstein's tiny, live model of San Francisco International. Tiny LAX brings the idea to LAX.*

▶ **Live site:** https://tinylax.rkripesh10.workers.dev

<a href="media/tinylax-trailer.mp4"><img src="media/tinylax-preview.webp" alt="Tiny LAX trailer preview: diving through the clouds into LAX" width="100%"></a>

🎬 **[Download the full trailer (43 s, 1080p MP4, with music)](media/tinylax-trailer.mp4)**

---

## What's in it

| | |
|---|---|
| **Live flights** | Every aircraft in the air near LAX is a real flight from ADS-B, updated every 3 seconds. Tap one for its callsign, type and route. |
| **Built from real data** | Runways, taxiways, terminals and the city around them come from OpenStreetMap, rendered tile by tile in Blender into one consistent miniature style. |
| **Aircraft** | 3D aircraft rendered in Blender at 64 headings, with one sprite sheet per model and airline livery. |
| **At the gate** | Estimated gate traffic based on current terminal tenants, with jet bridges and ground-service vehicles. |
| **On the airfield** | Simulated arrivals and departures follow the real taxiway network and LAX's runway flows: west flow by day, Over-Ocean Operations after midnight. |
| **Landside** | Traffic on both levels of the Central Terminal Area loop. Taxis, Uber and Lyft use their real signed LAX-it pickup zones, and the SkyLink people mover runs its route. |
| **Up to date** | Terminal 5 appears as the construction site it is today, and airlines that no longer fly are gone. |
| **Day and night** | Follows the sun on LA time: nav lights, beacons and strobes, landing lights, lit terminals and street lights placed the way LA places them. |

## How it works

```mermaid
flowchart LR
  A[ADS-B network<br/>adsb.fi] -->|every 3 s| R[Relay<br/>Vercel function]
  R --> D[Live feed<br/>Cloudflare Durable Object]
  D -->|WebSocket push| B1[Browser]
  D -->|WebSocket push| B2[Browser]
  D -->|WebSocket push| B3[Browser]
  S[Static site + rendered tiles<br/>Cloudflare] --> B1 & B2 & B3
```

- **One poll for everyone.** A single Cloudflare Durable Object fetches the live feed while anyone is watching and pushes each update to every open tab over WebSockets. Visitor count doesn't change the load on the data provider.
- **Relay.** The free ADS-B feeds refuse requests from Cloudflare Workers, so a small Vercel function fetches the data and hands it to the Worker.
- **Runs for $0.** Static hosting on Cloudflare plus free tiers on both platforms, with no card on file. If a free limit is ever hit, the live feed pauses instead of billing, and the simulated airport keeps running.
- **Offline render pipeline.** Blender scripts build the airport scene from OpenStreetMap and render the map tiles and aircraft sprite sheets. Python tools pack the sprites, then place street lights, road markings and traffic routes.
- **Client.** Plain JavaScript on a 2D canvas, with no framework: tiled isometric map, sprite aircraft, a taxiway graph for ground movements, and day/night lighting.

## Tech

JavaScript (Canvas 2D) · Cloudflare Workers, Durable Objects and static assets · Vercel Functions · Blender (Python) · Python / Pillow · OpenStreetMap · ADS-B (adsb.fi)

## Credits

- Inspiration: [Tiny SFO](https://tinysfo.com) by Eliot Hertenstein
- Live aircraft positions: [adsb.fi](https://adsb.fi) community network (non-commercial use)
- Flight routes: [adsbdb](https://www.adsbdb.com)
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Trailer music: ["The Weekend"](https://pixabay.com/music/upbeat-the-weekend-117427/) by chill_background, via Pixabay

---

*The source code is private. This repository is a showcase of the project.*
*Built by [@kripeshr22](https://github.com/kripeshr22).*
