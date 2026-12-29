# Roadmap

What we want to add to the [3D Supra](https://silvertec-belgium.github.io/supra-a90-take-apart/), and in which order. What is finished stands in the [changelog](CHANGELOG.md).

This is a hobby project, so there are no dates and no promises. The order can change, for example when many people ask for the same thing. **Is something important to you?** Click the item and give it a thumbs up, or [share your own idea](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=request-a-feature.yml). You can also see [all items in one list](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues?q=is%3Aissue+label%3Aroadmap).

| | When | What it is about |
|---|---|---|
| 🔴 | [Very short term](#very-short-term) | A more realistic 3D model. [You can help](#how-you-can-help-with-realism) |
| 🟠 | [Middle term](#middle-term) | Schematics for a fast lookup, and getting the app ready for more than one Supra |
| 🔵 | [Long term](#long-term-all-other-models) | The 32 other models |
| ⚪ | [Extremely long term](#extremely-long-term) | Big ideas that may never happen |

## Very short term

- **[More realism.](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/3)** The 3D model should look as real as possible. We are working on the first two steps now:
  1. **Right shapes and sizes**, compared with Toyota's drawings. Parts that touch on the real car should touch here too.
  2. **Finer details**: rounder edges, bolts, and the rough surface of cast metal.
  3. **Better materials**, light and reflections.
  4. **Detail that suits your device.** A fast computer shows everything. A slower computer or phone gets less detail by itself, or you choose the level.
- **[Choose your car by its model code.](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/1)** My car shows all 33 models, and tells which ones are ready.

## How you can help with realism

Toyota's drawings show which parts there are, but not every curve and surface. **Photos of a real car help the most.** The intake manifold is a good example: in [version 2.3.3](CHANGELOG.md) it was built again from photos of a real engine.

Look at your own Supra next to the 3D model. What is different?

![The engine bay in the 3D model, as it looks today](docs/engine-bay.jpg)

**Most wanted right now**

These photos of a 3.0 six-cylinder would help the most. Left and right are seen from the driver's seat.

| | Part | From which side |
|:---:|---|---|
| 1 | **Engine block** | From the right (the side of the turbo and the exhaust) and from below, if possible with the turbo or the cover under the engine off |
| 2 | **Top of the engine** | From above, with the plastic engine cover off, so the cylinder head cover and the ignition coils show |
| 3 | **Both strut towers** | From above |
| 4 | **Air filter box** | From the front, on the right side of the car |
| 5 | **Brake fluid reservoir and brake booster** | From above, on the driver's side of a left-hand drive car |
| 6 | **Oil pan** | From below, front and side, with the cover under the engine off |
| 7 | **Front of the engine with the coolant hoses** | From the front, with the black panel above the radiator off |

**What else we can use**

| What | What helps us most |
|---|---|
| **Engine bay** | With the engine cover and the other covers off, from the front and from both sides |
| **Hard to see places** | The turbo side, the back of the engine, and how hoses and wires run |
| **Underneath** | With the covers off: the gearbox, the exhaust, the axles and the suspension |
| **Loose parts** | A part that is off the car, from all sides. Very useful during a repair or a rebuild |
| **Surfaces** | Close-ups of plastic, cast aluminum, rubber, stickers and markings |
| **Sizes** | Length, width and height of a part, or a 3D scan that you made yourself |

**How to take a useful photo**

- Take several photos of the same part: front, back, both sides, top and bottom.
- Stand a little further away and zoom in. Very close by, the shape gets distorted.
- Use daylight and no flash, and check that the photo is sharp.
- Put a ruler next to the part, so we can see how big it is.
- Tell which car it is: the model code or the year, the engine and the gearbox.

**Where to send it**

- Photos of one part: use [Improve a part](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=improve-a-part.yml). You need its exact part number, and there is a photo field for each side.
- Other photos and sizes: add them as a comment to [More realism](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/3).
- Something that looks wrong: use [Report a problem](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/new?template=report-a-problem.yml). A screenshot of the app next to a photo from the same side works best.
- How smoothly it runs on your phone or tablet: tell us in [Tested on real phones and tablets](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/4).

You need a free GitHub account.

**Good to know**

- Only share photos and scans that you made yourself. We use them to get the shape, the color and the surface of a part right.
- Everything you post is public. Leave out your license plate, chassis number and faces, and remove the location from the photo.
- Be safe: only with the engine off and cold, and never under a car that stands on just a jack.

## Middle term

- **[Room for more models.](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/2)** Load only what is different for your car, so the page does not get slower with every model.
- **[Tested on real phones and tablets](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/4)**, with the picture quality set right for each.
- **[Schematics, in 2D and 3D.](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/16)** For people who want to look up a part fast. This comes after [More realism](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/3), because the 3D model has to be better first.
  - On the first screen you choose: the schematics, or the whole car in 3D.
  - The schematics have the same folders as the car, each with a small preview picture. Every car model gets its own set.
  - In a folder you see the drawing in 2D with its labels, and a parts list with descriptions. One button switches the same drawing to 3D.

## Long term: all other models

Today the app shows one model in full: `DB41L-ZRLW`, the European 3.0 automatic with left-hand drive. Toyota made 32 others. Many of them share the same parts, so we do not add them one by one. **Each step below builds one new thing, and that makes several models possible.**

Right-hand drive and the 2.0 are possible with the 3D model of today: that has been looked into. The other steps still have to be. Every model also needs its own drawings and part numbers, so a step can still change or be dropped.

| Step | What is new | What it takes | Models | Model codes |
|:---:|---|---|:---:|---|
| 1 | **[American part numbers](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/5)** | Same engine as today. The American look is already in the app, the American part numbers are not. | 1 | `DB43L-ZRLA` |
| 2 | **[The stronger 3.0 engine (382 or 387 hp)](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/6)** | A different cylinder head with six exhaust ports instead of two, so also another exhaust manifold and turbocharger. | 2 | `DB03L-ZULA`, `DB01L-ZULW` |
| 3 | **[The update of 2022](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/7)** | Changes to the suspension and other parts in later cars. | 3 | `DB07L-ZULA`, `DB45L-ZRLW`, `DB05L-ZULW` |
| 4 | **[The 6-speed manual](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/8)** | Another gearbox, a clutch, a third pedal and a gear lever, with the gears moving as in the automatic. | 3 | `DB07L-MULA`, `DB45L-MRLW`, `DB05L-MULW` |
| 5 | **[Right-hand drive, 3.0](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/9)** | The dashboard, pedals and steering change sides. The steering column needs a new route past the turbocharger. The engine stays. | 10 | `DB02-ZURW`, `DB06-ZURW`, `DB06-MURW`, `DB42-ZRRW`, `DB42R-ZRRW`, `DB46R-ZRRW`, `DB46R-MRRW`, `DB02R-ZURW`, `DB06R-ZURW`, `DB06R-MURW` |
| 6 | **[The 2.0 with 255 or 258 hp](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/10)** | Most of the four-cylinder engine has to be built again. The automatic gearbox can stay. | 4 | `DB23L-ZTLA`, `DB21L-ZTLW`, `DB27L-ZTLA`, `DB25L-ZTLW` |
| 7 | **[Right-hand drive, 2.0](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/11)** | Brings the two steps before it together. | 4 | `DB22-ZTRW`, `DB26-ZTRW`, `DB22R-ZTRW`, `DB26R-ZTRW` |
| 8 | **[The 2.0 with 197 hp](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/12)** | The basic version, with smaller brakes and normal dampers. | 5 | `DB82-ZSRW`, `DB81L-ZSLW`, `DB82R-ZSRW`, `DB85L-ZSLW`, `DB86-ZSRW` |

<details>
<summary><b>Toyota GR Supra (A90, 2019–2026) — Full Submodel & Transmission Codes Ranked by Estimated Popularity</b></summary>

> **Suffix Quick Reference:**
> - **1st letter after hyphen (Transmission):** `Z` = 8-speed ZF Automatic (`8HP51`) · `M` = 6-speed ZF Manual (`GS6L50TZ` / `S6-53`)
> - **2nd letter (Engine/Grade):** `U` = B58H 3.0L (382 hp / 387 PS) · `R` = B58 3.0L (335 hp / 340 PS) · `T` = B48H 2.0L (255 hp / 258 PS) · `S` = B48L 2.0L (194 hp / 197 PS)
> - **3rd letter (Steering):** `L` = LHD · `R` = RHD
> - **4th letter (Market/Spec):** `A` = USA/North America · `W` = Europe/Japan standard catalog code
>
> *Note: Production ran from March 2019 to March 2026. Exact global unit counts per submodel code are not published by Toyota; this ranking orders variants from most common to rarest based on regional sales volume, model-year span, and AT vs. MT take rates.*

| Rank (Est.) | Full Model Code | Market(s) | Engine & Power | Transmission | Prod. Period | What Sets It Apart |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `DB03L-ZULA` | USA | B58H 3.0L I6 (382 hp) | 8AT (`Z`) | 2020–2022 | Peak-volume US GR Supra; introduced the upgraded 6-port B58H. |
| **2** | `DB07L-ZULA` | USA | B58H 3.0L I6 (382 hp) | 8AT (`Z`) | 2022–2026 | Refreshed US 3.0L automatic; includes 2023+ chassis updates and late-run editions. |
| **3** | `DB07L-MULA` | USA | B58H 3.0L I6 (382 hp) | 6MT (`M`) | 2022–2026 | Refreshed US 3.0L 6-speed manual; includes A91-MT and 45th Anniversary/Final Edition manuals. |
| **4** | `DB43L-ZRLA` | USA | B58 3.0L I6 (335 hp) | 8AT (`Z`) | 2019–2020 | Launch-year (2020 MY) US 3.0L with the original 2-port B58; includes the 1,500-unit Launch Edition. |
| **5** | `DB41L-ZRLW` | Europe | B58 3.0L I6 (340 PS) | 8AT (`Z`) | 2019–2022 | Primary early European LHD 3.0L; kept the 340 PS tune longer due to WLTP/GPF rules. |
| **6** | `DB45L-ZRLW` | Europe | B58 3.0L I6 (340 PS) | 8AT (`Z`) | 2022–2026 | Refreshed European LHD 3.0L automatic with updated suspension tuning. |
| **7** | `DB45L-MRLW` | Europe | B58 3.0L I6 (340 PS) | 6MT (`M`) | 2022–2026 | Refreshed European LHD 3.0L 6-speed manual (ZF `GS6L50TZ` with rev-matching). |
| **8** | `DB23L-ZTLA` | USA | B48H 2.0L I4 (255 hp) | 8AT (`Z`) | 2020–2022 | Early US 2.0L turbo four-cylinder (launched 2021 MY); lighter nose, lower entry price. |
| **9** | `DB21L-ZTLW` | Europe | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2019–2022 | Early European LHD 2.0L high-output; popular in high-displacement-tax EU countries. |
| **10** | `DB02-ZURW` | Japan | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2020–2022 | JDM upgraded 3.0L RZ automatic (6-port B58H). |
| **11** | `DB06-ZURW` | Japan | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2022–2026 | Refreshed JDM 3.0L RZ automatic. |
| **12** | `DB06-MURW` | Japan | B58H 3.0L I6 (387 PS) | 6MT (`M`) | 2022–2026 | Refreshed JDM 3.0L RZ 6-speed manual; includes late-run special editions. |
| **13** | `DB42-ZRRW` | Japan | B58 3.0L I6 (340 PS) | 8AT (`Z`) | 2019–2020 | Launch-year JDM 3.0L RZ with the original 340 PS tune. |
| **14** | `DB27L-ZTLA` | USA | B48H 2.0L I4 (255 hp) | 8AT (`Z`) | 2022–2024 | Refreshed US 2.0L automatic; dropped after the 2024 MY (for 2025 MY). |
| **15** | `DB25L-ZTLW` | Europe | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2022–2024 | Refreshed European LHD 2.0L automatic (discontinued alongside the 2.0L phase-out). |
| **16** | `DB22-ZTRW` | Japan | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2019–2022 | JDM 2.0L SZ-R (adaptive suspension and larger brakes over base SZ). |
| **17** | `DB42R-ZRRW` | Europe (RHD) | B58 3.0L I6 (340 PS) | 8AT (`Z`) | 2019–2022 | Early UK/RHD European 3.0L automatic (includes UK/EU A90 Edition). |
| **18** | `DB46R-ZRRW` | Europe (RHD) | B58 3.0L I6 (340 PS) | 8AT (`Z`) | 2022–2026 | Refreshed UK/RHD European 3.0L automatic retaining the 340 PS EU tune. |
| **19** | `DB46R-MRRW` | Europe (RHD) | B58 3.0L I6 (340 PS) | 6MT (`M`) | 2022–2026 | Refreshed UK/RHD European 3.0L 6-speed manual retaining the 340 PS EU tune. |
| **20** | `DB26-ZTRW` | Japan | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2022–2026 | Refreshed JDM 2.0L SZ-R automatic. |
| **21** | `DB22R-ZTRW` | Europe (RHD) | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2019–2022 | Early UK/RHD European 2.0L automatic. |
| **22** | `DB26R-ZTRW` | Europe (RHD) | B48H 2.0L I4 (258 PS) | 8AT (`Z`) | 2022–2024 | Refreshed UK/RHD European 2.0L automatic. |
| **23** | `DB02R-ZURW` | Europe (RHD) | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2020–2022 | Rare RHD European/export 3.0L automatic with 6-port B58H. |
| **24** | `DB06R-ZURW` | Europe (RHD) | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2022–2026 | Rare RHD European/export refreshed 3.0L automatic with B58H. |
| **25** | `DB06R-MURW` | Europe (RHD) | B58H 3.0L I6 (387 PS) | 6MT (`M`) | 2022–2026 | Rare RHD European/export refreshed 3.0L manual with B58H (incl. Final Edition specs). |
| **26** | `DB82-ZSRW` | Japan | B48L 2.0L I4 (197 PS) | 8AT (`Z`) | 2019–2022 | Entry-level JDM 2.0L SZ (197 PS, smaller brakes, non-adaptive dampers). |
| **27** | `DB81L-ZSLW` | Europe | B48L 2.0L I4 (197 PS) | 8AT (`Z`) | 2019–2022 | Rare European LHD base 197 PS 2.0L automatic. |
| **28** | `DB82R-ZSRW` | Europe (RHD) | B48L 2.0L I4 (197 PS) | 8AT (`Z`) | 2019–2022 | Rare UK/RHD European base 197 PS 2.0L automatic. |
| **29** | `DB85L-ZSLW` | Europe | B48L 2.0L I4 (197 PS) | 8AT (`Z`) | 2022–2024 | Late-model European LHD base 197 PS 2.0L automatic. |
| **30** | `DB86-ZSRW` | Japan | B48L 2.0L I4 (197 PS) | 8AT (`Z`) | 2022–2026 | Late-model JDM base 197 PS 2.0L SZ automatic. |
| **31** | `DB01L-ZULW` | Europe (LHD) | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2020–2022 | Ultra-rare LHD export/EU-catalog 3.0L automatic with 6-port B58H. |
| **32** | `DB05L-ZULW` | Europe (LHD) | B58H 3.0L I6 (387 PS) | 8AT (`Z`) | 2022–2026 | Ultra-rare LHD export/EU-catalog refreshed 3.0L automatic with B58H. |
| **33** | `DB05L-MULW` | Europe (LHD) | B58H 3.0L I6 (387 PS) | 6MT (`M`) | 2022–2026 | Ultra-rare LHD export/EU-catalog refreshed 3.0L manual with B58H. |

</details>

## Extremely long term

- **[A small version for the screen in the car](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/13)** (iDrive 6). The [README](README.md#build-it-into-idrive-6) tells what that takes.
- **[Special editions](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/14)** with their own parts, such as the A90 Final Edition.
- **[Two models side by side](https://github.com/Silvertec-belgium/supra-a90-take-apart/issues/15)**, to see what is different between them.
