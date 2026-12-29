# Supra A90 take-apart

Take a Toyota GR Supra apart in your browser. This is an interactive 3D model of the 3.0 six-cylinder with the 8-speed automatic, from the paint down to the pistons, the gears and the wiring.

### [▶ Open the 3D Supra](https://silvertec-belgium.github.io/supra-a90-take-apart/)

It is free for **non-commercial use**, and there is nothing to install. Read the [user guide](USER-GUIDE.md), see [what is new](CHANGELOG.md), or look at [what is planned](ROADMAP.md).

> **Please note:** this is a hobby project, not a Toyota product and not a repair manual. Shapes, part numbers, prices, torques and repair steps can be wrong. Read the [disclaimer](#disclaimer) before you work on a car.

[![Red GR Supra in a city street at night](docs/car.jpg)](https://silvertec-belgium.github.io/supra-a90-take-apart/)

## Gallery

All pictures are made in the app itself. You choose the place, the light and the color.

| Mountain road, dawn | Coast, dusk |
|---|---|
| ![Blue Supra on a mountain road at dawn](docs/mountain-dawn.jpg) | ![Gray Supra at the coast at dusk](docs/coast-dusk.jpg) |
| **Race track, dusk** | **City street, dawn** |
| ![White Supra on the start line at dusk](docs/track-dusk.jpg) | ![White Supra in a wet city street at dawn](docs/city-dawn.jpg) |
| **Garage, daylight** | **Mountain road, night** |
| ![Yellow Supra in the garage](docs/garage-day.jpg) | ![Silver Supra in front of a lit tunnel](docs/mountain-night.jpg) |
| **Coast, dawn** | **Coast, night** |
| ![Red Supra at the coast at dawn](docs/coast-dawn.jpg) | ![Red Supra at the coast at night](docs/coast-night.jpg) |
| **Mountain road, daylight** | **Car park, dusk** |
| ![Red Supra near snowy mountains](docs/mountain-day.jpg) | ![Red Supra on the car park at dusk](docs/carpark-dusk.jpg) |

**Taken apart**

| Whole car in the garage | Whole car |
|---|---|
| ![The car in separate pieces in the garage](docs/garage-exploded.jpg) | ![The car in separate pieces](docs/exploded.jpg) |
| **Engine** | **Transmission** |
| ![The six-cylinder engine in separate pieces](docs/engine-exploded.jpg) | ![The 8-speed automatic in separate pieces, with the propeller shaft and the differential](docs/gearbox-exploded.jpg) |

**Cutaway and rolling chassis**

**Cutaway** slices the car open along a line you choose. The engine and the gearbox are cut open too, and you can let the engine run. **Rolling chassis** leaves out the body panels and the interior, and shows what the car stands and drives on, held by a show stand of black tubes and clear plates.

| Cutaway, lengthwise | The engine and the gearbox, cut open |
|---|---|
| ![White Supra sliced lengthwise](docs/cutaway.jpg) | ![The housings of the engine and the gearbox cut open, with the crankshaft, pistons and gears whole](docs/cutaway-engine.jpg) |
| **Cut edges painted red** | **Cutaway, from above** |
| ![White Supra sliced lengthwise, with the cut edges painted red](docs/cutaway-red.jpg) | ![Blue Supra without its upper half, seen from above](docs/cutaway-top.jpg) |
| **Rolling chassis** | **Rolling chassis in separate pieces** |
| ![The floor of the car on a show stand, with the engine, gearbox, suspension, steering, brakes and wheels](docs/rolling-chassis.jpg) | ![All parts of the rolling chassis apart](docs/rolling-chassis-exploded.jpg) |
| **The exhaust, from below on the lift** | **The exhaust gas on its way out** |
| ![Red Supra on the lift in the garage, with two exhaust pipes that go around the differential into the rear muffler](docs/exhaust-below.jpg) | ![The running gear with the exhaust, and dashed lines that split over the two pipes](docs/sim-exhaust.jpg) |

**How it works inside**

Under **Simulate** you see what you cannot see in a real engine. Both coolant circuits are complete, with their pumps, hoses, radiators and reservoirs. The fuel injection runs in slow motion.

| Both coolant circuits, from a cold start to a hot engine | Only the cooler circuit of the charge air |
|---|---|
| ![The engine and the radiators with moving coolant in color, and a meter with the opening of every valve](docs/sim-coolant.jpg) | ![The heat exchanger, the electric pump, the charge air cooler and the small reservoir, with moving coolant](docs/sim-charge-air.jpg) |
| **Fuel injection in all six cylinders** | **The six jets, seen from below** |
| ![The six pistons on the crankshaft, with an injector that sprays fuel in green above one of them](docs/sim-fuel.jpg) | ![The six jets of fuel between the valves, seen from the piston](docs/sim-fuel-below.jpg) |

**A repair job, step by step**

Every step takes the right parts off, and shows the torques, the part numbers and what to replace. A tag tells [where the step comes from](#where-the-repair-jobs-come-from).

| Front brake pads and discs | Spark plugs and ignition coils |
|---|---|
| ![Step 4 of the brake job: take out the pads](docs/job-brakes.jpg) | ![Step 3 of the spark plug job: unscrew the spark plugs](docs/job-spark-plugs.jpg) |

**Look up a part and what it costs**

Search by name or number, or open a drawing. The drawings are made from the 3D model, so you can turn them. Parts in orange can be used only once. Prices are [only a guide](#disclaimer): "about" means an estimate.

| Search by name or number | A drawing with the part numbers and prices |
|---|---|
| ![Searching for water pump gives 15 parts, each with a number and a price](docs/parts-search.jpg) | ![The turbocharger and its small parts, each with a number, a name and a price](docs/parts-drawing.jpg) |
| **One part, with its estimated price** | **Order list with the total** |
| ![The turbocharger in blue, with an estimated price in Europe and the American list price](docs/parts-price.jpg) | ![An order list for the front brakes with quantities and the estimated total](docs/parts-order.jpg) |
| **Where is it? For example the sensors** | **All parts of the car** |
| ![The car as a faint outline, with every sensor in the color of its group](docs/parts-sensors.jpg) | ![The whole car taken apart, with part names](docs/guide-parts.jpg) |

**Inside, engine and wiring**

| Black interior | Seats |
|---|---|
| ![The dashboard and the black interior](docs/inside.jpg) | ![The black sport seats](docs/seats.jpg) |
| **Engine** | **Electrical system** |
| ![The engine on its own](docs/engine.jpg) | ![The wiring of the whole car in colors](docs/electrical.jpg) |
| **The engine bay without the engine cover** | |
| ![The open hood of the red Supra, with the head cover, the ignition coils, the intake manifold and the throttle body](docs/engine-bay.jpg) | |

## User guide

This is the short version. The **[full user guide](USER-GUIDE.md)** explains every screen with pictures.

It works in recent versions of Firefox, Chrome, Edge and Safari, on a computer, tablet or phone. The first load takes a moment, because the whole car is about 10 MB.

**1. Move around.** You can look at the car from any side:

| | Mouse | Touch |
|---|---|---|
| Turn | Drag | One finger |
| Zoom | Scroll wheel | Pinch |
| Move | Right-click and drag | Two fingers |
| See what a part is | Click | Tap |
| Turn around that part | Double-click | Double-tap |

**2. Take the tour.** The button at the top right shows how the car works in a few minutes. It is a good place to start.

**3. Set up your car.** Click **Set up my car**, choose Europe or the United States, and pick your version. The equipment is filled in for you, and you can change every line. The picture, the part numbers, the workshop and the prices follow.

**4. Choose what you want to see.** The buttons above the picture switch between these views:

| Button | What you see |
|---|---|
| **Whole car** | The complete car |
| **Cutaway** | The car sliced open lengthwise, crosswise or from above. A slider decides where. The engine and gearbox can be whole, cut open or in half, and the cut edges in the real material or painted red. |
| **Rolling chassis** | The bare floor with the engine, gearbox, suspension, steering, brakes and wheels, on a show stand |
| **Running gear** | Only the suspension, steering, brakes, drive shafts and wheels |
| **Engine**, **Gearbox**, **Electrical** | Only that section |

The tabs do the rest:

| Tab | What you do there |
|---|---|
| **View** | Show the car assembled, see-through, exploded or laid out on the floor. Choose one of six places and the time of day |
| **Controls** | Open the doors, windows, hood and hatch, switch the lights, and lift the car |
| **Simulate** | Start the engine, change gear and steer, and watch everything move in slow motion. See how the coolant warms up and how the fuel is injected |
| **Colors** | **Outside**: pick a factory color or mix your own. **Inside**: choose the interior, with the camera in the car |
| **Parts** | Take single parts off the car, or look up a part by name or number, with a drawing and a price |
| **Workshop** | Strip the car, find things, follow repair jobs and keep an order list |

**5. Work in the workshop.**

- **Strip** takes the car, or one section of it, apart layer by layer. Switch to **Exploded** or **Laid out** to see all its parts at once, and tap a part for its name and number.
- **Find** shows where things are: earth points, fuses, control units, sensors, pipes and wiring.
- **Jobs** explains 40 repairs step by step, with torques and the parts you need. A tag shows [where each job comes from](#where-the-repair-jobs-come-from).
- **Order** keeps your list of part numbers, to copy or print.

Parts in **orange** can be used only once: always fit a new one.

## Where the repair jobs come from

Every job has a tag, and every step has a small mark. With the buttons above the list you see the jobs from one source only.

| Tag | What it means |
|---|---|
| **Toyota manual** | From Toyota's repair manual for the 2020 Supra, US edition. The step names the page. The text is shortened and rewritten with AI, and Toyota did not check it. |
| **AI-written** | Not in that manual. Written by AI from general workshop knowledge, so check it before you rely on it. A single sentence like this in a step from the manual is shown apart, as an "AI note". |
| **BMW training** | An extra tip from a BMW training document about this engine, the B58TU, from July 2018. BMW wrote it for its own cars, and it is told in our own words. Toyota's repair manual for the Supra does not mention it. |
| **Owner tip** | A tip from another Supra owner. It is read before it is added, but nobody tested it on your car. |

At this moment, 38 of the 40 jobs are based on the manual. The front fender and the welded side panel are not in it.

## Share a tip

Did you do a job on your own Supra? Open that job in the app, choose the step and press **Share your own tip**, or [open the form here](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=share-a-tip.yml). You can add photos. Every tip is read first, so it does not appear in the app straight away. You need a free GitHub account, and what you post is public.

## Report a problem or share an idea

Everything helps to make this better, small things too.

| | |
|---|---|
| **[Report a problem](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=report-a-problem.yml)** | Something doesn't work, a part looks wrong or sits in the wrong place, or a part number, price or repair step is not correct |
| **[Improve a part](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=improve-a-part.yml)** | A part looks different on your own Supra. Give its part number, tell what must be improved, and add a photo of at least one side |
| **[Share an idea](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=request-a-feature.yml)** | A new feature, a nicer look, more detail on a part, or something that could be easier |
| **[Share a repair tip](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=share-a-tip.yml)** | Something you learned while you worked on your own Supra |
| **[Share photos of real parts](ROADMAP.md#how-you-can-help-with-realism)** | Help to make the 3D model more realistic, with photos or sizes of the parts of your own Supra |

You can add photos and screenshots. You need a free GitHub account, and what you post is public. The [roadmap](ROADMAP.md) shows what is planned, such as the other Supra models. You can also [see what others asked](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues?q=is%3Aissue).

## Which Supra is it?

The model starts as a European 3.0 from 2019 with left-hand drive (model code DB41L-ZRLW). Under **My car** you can change it to yours. Parts for other versions and countries are marked. The 32 other models are on the [roadmap](ROADMAP.md#long-term-all-other-models).

## Disclaimer

**Not a repair manual.** The jobs in the workshop are short summaries to help you understand the work. Most of them are based on Toyota's repair manual for the 2020 Supra, US edition, so your car can differ. Some steps and notes are written by AI, and the app marks them. Steps, warnings and special tools can be missing. Always follow the official manual for your own car, and leave the work to a qualified mechanic if you are not sure.

**Some work is dangerous.** Airbags and belt tensioners, the fuel system, brakes, steering, the air conditioning, the 12 V battery and a lifted car can cause serious injury. Do not work on these with only this website as your guide.

**The model is not exact.** The main dimensions and the layout follow published data and photos of real cars. Many parts are simplified, and the places and sizes of small parts, wires, pipes and hoses are estimates. Do not use the model to measure, drill, cut or make parts.

**Part numbers can be wrong or out of date.** Toyota replaces numbers, and parts differ by country, year and equipment. Let a dealer check every number with your chassis number before you order.

**Prices are only a guide.** American prices are list prices without tax. European prices include 21% VAT, and those that say "about" are worked out from the American price. Nothing here is an offer to sell.

**No warranty.** Everything is provided "as is" and you use it at your own risk. As far as the law allows, the makers are not liable for damage, injury, cost or loss that comes from using it.

**Not official.** This project is not made, checked, sponsored or approved by Toyota, BMW, ZF or any other company. Names and logos belong to their owners.

## Build it into iDrive 6?

The A90 has a BMW iDrive 6 screen, and more and more people are making their own apps for it. **It would be really cool to see a slimmed-down version of this 3D Supra running in the car itself.** If you build apps for iDrive 6, you are very welcome to try.

Some ideas for a small version:

- the engine or the gearbox turning on the screen, driven by the real rpm and gear;
- a "where is it?" guide for fuses, earth points, sensors and filters;
- the fluids and tightening torques as a simple list;
- a walk around the exploded car, made of pictures that are drawn beforehand.

Good places to start are [NBTFoundry](https://nbtfoundry.github.io/), [ID6 apps](https://github.com/inotbarnacle/ID6_apps_prerelease), [a90_supra_id6](https://github.com/Hyuria/a90_supra_id6) and the [Supra forum](https://www.supramkv.com/threads/id6-custom-apps.40658/). These are separate projects that we have not tested.

**Good to know before you start**

- The apps we looked at are native programs, not websites. This page is made for a modern browser, so it needs a new, much lighter version.
- The screen of the head unit is wide and low, and differs per car. One of these projects supports 800 × 480 up to 1920 × 720 pixels.
- You may adapt the parts that we made ourselves for a free, non-commercial iDrive 6 app. The **car body, interior, rims and calipers must stay out**, because that 3D model belongs to its maker. The exact conditions are in [LICENSE.md](LICENSE.md#3-your-own-idrive-6-project).
- Changing the software of a head unit can break it and can affect your warranty. That is at your own risk. Never use such an app while you are driving.

Are you working on this, or do you need the readable source code of a part? [Let us know](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues). We would love to see it.

## Privacy

There are no accounts, cookies or trackers in the page. Your settings and your order list stay in your own browser. The page loads its font from Google Fonts.

## Run it offline

Click **Code**, then **Download ZIP**. Extract the zip and double-click `index.html`. The [changelog](CHANGELOG.md) tells what changed in each version.

## Terms of use and credits

**You may use this project for non-commercial purposes only.** You may open it, share the link, use it for your hobby or study, and share pictures of it for free. You may not sell it, use it in or for a business, or upload a copy somewhere else. This is not an open-source project. The full terms are in [LICENSE.md](LICENSE.md).

- **Car body, interior, rims and brake calipers**: based on the 3D model "Toyota Supra 2020 HQ Interior" from CGTrader. It belongs to its original maker and is used here under license. Do not extract, copy, share or sell it, or use it in another project.
- **3D engine**: [three.js](https://threejs.org), MIT license, © three.js authors.
- **Everything else**: © 2026 Silvertec-belgium.
