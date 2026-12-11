# Kalad Thangal Tirur — Clinic Website

[Open the live Malayalam website](https://kalad-thangal-tirur.vercel.app/)

A responsive clinic information website for Tirur, Kerala. It gives visitors direct access to opening hours, common questions, location, and contact information. Muflih built the site and contributed to its source through `muflih917`.

## Features

- Malayalam-first navigation with direct links to the weekly schedule and FAQ.
- A location and contact section for practical visitor information.
- Responsive styling and a Three.js background, with separate assets and page scripts.

## Stack and architecture

HTML, CSS, JavaScript, Three.js, and Font Awesome. The site is static and the browser renders the interface and interactions.

```mermaid
flowchart LR
    Visitor[Visitor] --> Page[Static HTML page]
    Page --> Content[Schedule, FAQ and location]
    Page --> Assets[CSS, JavaScript and media]
    Assets --> Visuals[Three.js background and page interactions]
```

## Run locally

```bash
git clone https://github.com/muflih917/kalad_thangal_tirur.git
cd kalad_thangal_tirur
python -m http.server 8000
```

Open http://localhost:8000 and check the schedule, FAQ, location, and navigation on desktop and mobile. The project can also be previewed by opening `index.html` directly. The live site is the reference for current content.

## Credits

Font Awesome for icons, Google Fonts for typography, and Three.js for the animated background.
