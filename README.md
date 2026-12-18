<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Davi Lucas, software developer" />
</p>
 
<img align="right" width="130" src="./eu.png" alt="me" />
 
Hi, I'm Davi, a developer from Rio de Janeiro. I build web and mobile apps
with React, React Native and Node.js, using TypeScript where I can and Python
on the back end.
 
The two projects below started as things I needed myself: a flight planner
for my flight training, and a screen sharing room for my D&D group.
 
I'm currently a software development intern at Banco do Brasil and I'm
**open to front-end and full-stack roles**.
 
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
 
**A VFR flight planner for Brazilian pilots, on Android.**
 
The paid ones charge in dollars and are built for someone else's airspace.
This one pulls charts from DECEA's WMS, METAR and TAF off the NOAA feed,
solves route legs by Haversine, draws the terrain profile under the track,
and keeps 4,609 Brazilian airfields in local SQLite, so search still answers
with the phone in airplane mode. Six public services, no backend of my own,
so it costs nothing to keep running.
 
A single WMS request for all 46 WAC charts comes back 414, so they load in five
regional groups instead.
 
<img src="./assets/stack-navgate.svg" width="486" alt="React Native, TypeScript, Expo, MapLibre, SQLite" />
 
<p><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/metar-taf.jpg" alt="METAR and TAF" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/calculadora.jpeg" alt="Flight calculation" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/cartas-satelite.jpeg" alt="Charts over satellite" /><img width="24%" src="https://raw.githubusercontent.com/Davi-Tlr/NavGate/main/assets/screenshots/gps.jpeg" alt="GPS position" /></p>
 
<sub><i>Built as a university extension project at Estácio de Sá. A student pilot has used it in a real briefing; it does not replace official sources.</i></sub>
 
</td>
</tr>
</table>
 
<!-- ─────────────  Mazestream · GIF right  ───────────── -->
 
<table>
<tr>
<td width="55%" valign="middle">
 
## [Mazestream](https://github.com/Davi-Tlr/Mazestream)
 
**A screen sharing room you host yourself.**
 
Video over LiveKit, a whiteboard built on Konva, pointers that expire on
their own, and clips cut in the browser so the server never has to record
a thing. Two screens fit on stage at once, and the room has Free, Game,
RPG and Presentation layouts, because my table needed one that fit it.
 
One codebase ships as two distributions, local and self-hosted. `npm run verify`
builds and tests both, and the packages come out with SHA-256 checksums and the
commit they were built from. CI runs on Windows and Linux.
 
<img src="./assets/stack-mazestream.svg" width="419" alt="React, LiveKit, WebRTC, Docker, Node.js" />
 
<sub><i>Built with one other person, integrated by pull request. The LiveKit server, the packaging and the releases were my side of it.</i></sub>
 
</td>
<td width="45%" valign="middle">
 
<img src="./assets/mazestream.gif" width="100%" alt="A live Mazestream room with two screens on stage" />
 
</td>
</tr>
</table>
 
<!-- ─────────────  Work  ───────────── -->
 
## At work
 
Software development intern at Banco do Brasil since March 2026. I build
internal tools for my department: a Flask and Tailwind portal that brings the
team's apps into one place, a dashboard that tracks decarbonization credits,
and a few desktop automations. I also set up and maintain the Linux server
they run on. That code is private.
 
<img src="./assets/stack-dayjob.svg" width="396" alt="Python, Flask, pandas, SQLite, Linux" />
 
<p align="center">
  <img src="./assets/divider.svg" width="70%" alt="" />
</p>
 
<p align="center">
  <a href="https://linkedin.com/in/davitlr/">linkedin.com/in/davitlr</a>
  &nbsp;·&nbsp;
  <a href="mailto:davitlr.ti@gmail.com">davitlr.ti@gmail.com</a>
</p>
 