<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Davi Lucas, full-stack developer" />
</p>

<img align="right" width="130" src="./eu.png" alt="me" />

Hi, I'm Davi, a developer from Rio de Janeiro. I build web and mobile apps
with React, React Native, Node.js and TypeScript, and I use Python at work.

Below are two of my projects: NavGate, a flight planning app for Android,
and Mazestream, a self-hosted screen sharing app built with a friend.

I'm a software development intern at Banco do Brasil, open to front-end and
full-stack roles.

<br clear="both" />

<p align="center">
  <img src="./assets/divider.svg" width="70%" alt="" />
</p>

<!-- ─────────────  NavGate · GIF left  ───────────── -->

<table>
<tr>
<td width="36%" valign="middle">

<img src="./assets/navgate.gif" width="100%" alt="NavGate: airfield search, METAR/TAF, route planning and aeronautical charts" />

</td>
<td width="64%" valign="middle">

## [NavGate](https://github.com/Davi-Tlr/NavGate)

**A VFR flight planning app for Android, made for Brazilian airspace.**

It shows DECEA aeronautical charts, METAR and TAF from NOAA, route legs with
distance, heading, time and fuel, and the terrain profile along the route.
The 4,609 Brazilian airfields are stored locally in SQLite, so search works
offline. It uses six public services and has no backend, so it costs nothing
to run.

Loading all 46 WAC charts in a single WMS request failed with a 414 error, so
I split them into five regional groups.

<img src="./assets/stack-navgate.svg" width="486" alt="React Native, TypeScript, Expo, MapLibre, SQLite" />

<p><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/metar-taf.jpg" alt="METAR and TAF" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/calculadora.jpeg" alt="Flight calculation" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/cartas-satelite.jpeg" alt="Charts over satellite" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/gps.jpeg" alt="GPS position" /></p>

<sub><i>Built alone as a university extension project at Estácio de Sá. A student pilot has used it in a real pre-flight briefing. It does not replace official sources.</i></sub>

</td>
</tr>
</table>

<!-- ─────────────  Mazestream · GIF right  ───────────── -->

<table>
<tr>
<td width="55%" valign="middle">

## [Mazestream](https://github.com/Davi-Tlr/Mazestream)

**A self-hosted app for screen sharing and collaboration in small groups.**

Audio and video run on LiveKit. On top of the stream there are pointers,
reactions and drawings, plus a shared whiteboard built with Konva. Clips are
recorded in the browser, so the server doesn't process any video. Up to two
screens can be shown at once, with layouts for presentations, games and RPG
sessions.

The same codebase ships in two versions, local and self-hosted.
`npm run verify` builds and tests both, and the release packages include
SHA-256 checksums. CI runs on Windows and Linux.

<img src="./assets/stack-mazestream.svg" width="419" alt="React, LiveKit, WebRTC, Docker, Node.js" />

<sub><i>Built with a friend, integrated through pull requests. I handled the LiveKit server, the packaging and the releases.</i></sub>

</td>
<td width="45%" valign="middle">

<img src="./assets/mazestream.gif" width="100%" alt="A live Mazestream room with two screens on stage" />

</td>
</tr>
</table>

<!-- ─────────────  Work  ───────────── -->

## At work

**Software development intern, Banco do Brasil** · Mar 2026 to present

- Built a Flask and Tailwind portal that puts the department's tools in one
  place, with sector management, bulk editing and versioned releases. I
  designed the database and own every layer, including the DB2 integration.
- Built a 4-screen dashboard that tracks decarbonization credits. Its importer
  reads 50 spreadsheets from two sectors without code changes.
- Cut a registration update from 2 to 3 hours of manual work to under one hour.
- Set up and maintain the Linux server the team's tools run on.

<img src="./assets/stack-dayjob.svg" width="396" alt="Python, Flask, pandas, SQLite, Linux" />

<p align="center">
  <img src="./assets/divider.svg" width="70%" alt="" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/davitlr/">linkedin.com/in/davitlr</a>
  &nbsp;·&nbsp;
  <a href="mailto:davitlr.ti@gmail.com">davitlr.ti@gmail.com</a>
</p>
