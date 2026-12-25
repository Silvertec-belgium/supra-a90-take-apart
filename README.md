# Supra A90 take-apart

An interactive 3D model of the Toyota GR Supra A90 3.0 that runs in your browser. Look at the car from every side, open it, drive it, take it apart piece by piece, and look up its parts.

![The car](docs/car.jpg)

| Engine | Electrical | Exploded |
|---|---|---|
| ![Engine](docs/engine.jpg) | ![Electrical system](docs/electrical.jpg) | ![Exploded view](docs/exploded.jpg) |

## What you can do

- **View**: see the whole car, the engine, the gearbox, the running gear or the electrical system. Make it see-through, explode it, or lay every part out on the floor.
- **Controls**: open the doors, windows, hood and hatch, and use the lights, including the turn signals, the reverse light and the rear fog light. Put the car on a lift.
- **Drive**: start the engine, change gear, steer, and watch the pistons, valves and gears move in slow motion.
- **Paint**: choose a factory color or mix your own, in daylight, at dusk or at night.
- **Parts**: search the catalog by name or part number. Parts that you may use only once are clearly marked.
- **Workshop**: strip the car layer by layer, find earth points, fuses, sensors and wiring, follow jobs step by step, and keep an order list.

## Which car is it?

The reference car is a **DB41L-ZRLW**: 3.0 six-cylinder (B58, two-port exhaust manifold), 8-speed automatic, left-hand drive, sold in Belgium in August 2019. Parts for other versions are marked as such.

## How to open it

**On your own computer.** Click *Code*, *Download ZIP*, extract the zip, and double-click `index.html`. Extract it first: the page does not work from inside the zip.

**Online.** Turn on GitHub Pages for this repository: *Settings*, *Pages*, *Deploy from a branch*, branch `main`, folder `/ (root)`. After a few minutes the page is on `https://<your account>.github.io/<this repository>/`.

You need a recent version of Firefox, Chrome, Edge or Safari with 3D graphics (WebGL 2) turned on. The page sends nothing anywhere: your settings and your order list stay in your own browser.

## What is in the files

| File | What it is |
|---|---|
| `index.html`, `style.css` | The page and its looks |
| `supra.js` | The program, with [three.js](https://threejs.org) inside. The engine, gearbox, chassis, wiring and small parts are built here in code |
| `supra-data.js` | The body shape, textures and shadows, packed for this page |
| `docs/` | The pictures in this file |

There is nothing to install or build. Keep the files together in one folder.

## Accuracy

This is a model to explore and learn from, not a repair manual. The main dimensions and the layout follow published data and photos of real cars, but many parts are simplified. Always check part numbers with your dealer, and torques and work steps in the official repair manual, before you work on a car. Prices are indications.

## Rights

This is a personal, **non-commercial** project. It is not made, checked or approved by Toyota, BMW or ZF. Names and logos belong to their owners.

- **Car body, interior, rims and brake calipers**: based on the 3D model "Toyota Supra 2020 HQ Interior" from CGTrader. It belongs to its original maker and was licensed for this project only. You may not extract, copy, share or sell it, or use it in another project.
- **three.js**: MIT license, © three.js authors.
- **Everything else**: all rights reserved. There is no open-source license on this repository, so please ask before you reuse something.
