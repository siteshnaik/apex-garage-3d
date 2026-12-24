# Apex Garage 3D

A 3D car configurator that runs in your browser. Pick one of ten cars, change nearly everything on it, and watch the stats respond.

It is one HTML file with no libraries, no build step and no network requests. Every car, part, texture and sound is generated in code.

## Run it

Download `apex-garage-3d.html` and open it in a modern desktop browser with WebGL2. It works offline.

## The cars

| Car | Style |
| --- | --- |
| Kaiso 80 | Supra-inspired grand tourer |
| Raijin R4 | Skyline GT-R-inspired AWD coupe |
| Rotor Seven | RX-inspired rotary coupe |
| Kurowa MR | NSX / MR-inspired mid-engine coupe |
| Sora S-Drift | Silvia-inspired drift coupe |
| Pocket GTi | Compact hot hatch |
| Vento S4 | Sporty sedan |
| Brawler 390 | Classic muscle coupe |
| Tarmac WR4 | Rally AWD sedan |
| Hauler TX | Pickup and off-roader |

## Features

- **One-click builds:** Retro, Street, Drift, Track, Off-Road and Stance / Show, plus four wheel and stance bundles
- **Cosmetics:** five paint finishes, liveries, custom plates, window tint, underglow and exhaust flames
- **Bodywork:** hoods, bumpers, splitters, diffusers, wings, skirts, wide arches and roof gear
- **Performance:** engine, boost, nitrous, gearbox, exhaust, suspension, ride height, camber and brakes
- **Wheels and interior:** nine wheel styles, seven tyre types, seats, steering wheels, upholstery and a roll cage
- **Live stats:** performance, grip, drift, weight, aero and style, compared with the stock car
- **Studio:** three lighting setups, floor reflections, turntable, cutaway view and PNG screenshots
- **Saving:** six garage slots, JSON import and export, and undo / redo

## Controls

Drag to orbit, scroll to zoom, and right-drag or `Shift` + drag to pan.

| Key | Action |
| --- | --- |
| `1` to `6` | Exterior, Front 3/4, Rear, Wheel, Interior, Engine bay |
| `R` (hold) | Rev the engine |
| `L` | Change lighting |
| `F` | Reflections |
| `T` | Turntable |
| `C` | Cutaway |
| `H` | Open the hood |
| `P` | Save a screenshot |
| `Ctrl` + `Z` / `Ctrl` + `Y` | Undo / redo |

## How it works

- **Rendering:** hand-written WebGL2 with shadows, reflections and metal, rough and clearcoat materials
- **Cars:** built from parameters, with named mounting points so parts follow ride height, camber and track width
- **Textures:** carbon weave, tyre tread, brake rotors, liveries and plates are drawn to canvas at runtime
- **Sound:** engine, turbo whistle and backfires use the Web Audio API

## Good to know

- Stats are for fun. They come from the equipped parts, not from real vehicle data.
- Garage slots are saved in your browser. Export a build as JSON to keep a copy or move it to another device.
- On slower graphics hardware, the view gets less sharp while moving and sharpens again when it stops.
- Tested in Firefox on Windows. Chrome, Edge and Safari have not been tested yet.

This project is not affiliated with any car manufacturer. Names mentioned as inspiration belong to their owners.
