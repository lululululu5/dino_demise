# Product Requirements Document (PRD)

## Product Name

**DinoBurn Counter**

## Overview

DinoBurn Counter is an interactive retro-style web experience that estimates **how many dinosaurs would have been required to produce the fossil fuel burned during a car trip**.

The product combines:

* a playful educational concept about fossil fuels
* pixel-art dinosaurs
* a retro **gas station terminal aesthetic**
* interactive animations

The core calculation converts **fuel consumed → litres of fuel → ancient biomass required → dinosaur equivalents** based on estimates derived from research by Jeffrey S. Dukes (2003).

The goal is to create a **fun, shareable web tool** that visualizes fossil fuel consumption in an unexpected and memorable way.

---

# Goals

### Primary Goals

* Provide a simple tool where users can calculate how many **“dinosaurs worth of biomass”** their trip consumed.
* Deliver a visually engaging experience with **retro animations and pixel-art dinosaurs**.
* Create a **shareable output** users can post on social media.

### Secondary Goals

* Provide a simple explanation of the science behind fossil fuels.
* Reference the scientific research that inspired the calculation.
* Maintain a playful tone while including a factual disclaimer.

---

# Target Users

* Environmentally curious internet users
* Students and educators
* Climate communication projects
* People who enjoy retro web aesthetics
* Social media audiences looking for shareable tools

---

# Core Concept

A user enters information about a car trip.

The system calculates:

1. Fuel used during the trip
2. Ancient biomass required to produce that fuel
3. Equivalent number of dinosaurs

The results are displayed using **animated pixel dinosaurs** and retro UI elements.

---

# Scientific Basis

The conversion is based on research by **Jeffrey S. Dukes (2003)**.

Study:

**Burning Buried Sunshine: Human Consumption of Ancient Solar Energy**
Published in *Climatic Change*.

The study estimates that approximately:

**~89 metric tons of ancient biomass were required to produce one gallon of gasoline (≈3.8 L)**.

This translates to approximately:

**≈23,000 kg of ancient biomass per litre of gasoline**

This biomass will be converted into **dinosaur equivalents** using estimated dinosaur masses.

---

# Dinosaur Mass Reference

| Dinosaur      | Mass      |
| ------------- | --------- |
| Velociraptor  | 15 kg     |
| Deinonychus   | 80 kg     |
| Sauropelta    | 1500 kg   |
| Triceratops   | 8000 kg   |
| T-Rex         | 9000 kg   |
| Brachiosaurus | 40,000 kg |

These dinosaurs will be represented as **pixel-art sprites** in the interface.

---

# Functional Requirements

## 1. Trip Input

### MVP

User manually inputs:

* **Distance travelled (km)**

Optional:

* distance units toggle (km / miles)

### Future Version

Allow trip calculation using a **map input**:

Inputs:

* Starting location
* Destination

Requirements:

* Integration with a map API
* Automatic calculation of trip distance

Potential tools:

* Mapbox
* Google Maps Directions API
* OpenRouteService

---

## 2. Car Input

### MVP

User manually inputs:

* **Fuel consumption (L / 100 km)**

Example:

```
Car consumption: 7.2 L / 100 km
```

### Future Version

User selects:

* Car make
* Model
* Year

Requires:

* integration with a **vehicle fuel economy database**

Potential sources:

* FuelEconomy.gov
* CarQuery API
* EPA datasets

---

# Calculation Logic

### Step 1 — Fuel Used

fuel_used_L = distance_km × (consumption_L_per_100km / 100)

Example:

200 km trip
7 L/100km

Fuel used = 14 L

---

### Step 2 — Biomass Required

Based on Dukes (2003):

1 L fuel ≈ 23,000 kg ancient biomass

biomass_required = fuel_used_L × 23,000

Example:

14 L × 23,000
= 322,000 kg biomass

---

### Step 3 — Dinosaur Conversion

biomass_required ÷ dinosaur_mass

Example:

322,000 kg ÷ 9000 kg
= 36 T-Rex

---

# Output

The system should display:

Trip Summary

* Distance travelled
* Fuel consumed

Dinosaur equivalents:

Example output:

"You burned the fossil equivalent of:"

* 36 T-Rex
* 214 Sauropelta
* 21,466 Velociraptors

The UI should emphasize **the largest dinosaurs first**.

---

# Interactive Visual Design

## Design Theme

Retro computer terminal at a gas station.

Style inspirations:

* 1990s museum computer exhibits
* CRT monitor interfaces
* pixel art games
* old petrol station displays

Primary colors:

* dark backgrounds
* neon green terminal text
* orange / red gas station accents

---

# Animations

### Calculation Animation

When the user presses **Calculate**, a short animation sequence plays.

Example flow:

1. Gas pump animation fills a tank
2. Tank converts into crude oil barrels
3. Oil barrels convert into fossil bones
4. Bones assemble into dinosaurs
5. Final dinosaurs appear with numbers

Animation length target:
**3–5 seconds**

---

# Dinosaur Sprite Requirements

Pixel-art sprites required for:

* Velociraptor
* Deinonychus
* Sauropelta
* Triceratops
* T-Rex
* Brachiosaurus

Sprite requirements:

* 32×32 or 64×64 pixel format
* Idle animation
* walking animation (optional)
* extinction/disappearance animation (optional)

Each dinosaur should have:

* 2–4 animation frames

---

# UI Pages

## 1. Home Page

Elements:

* Retro terminal interface
* Input fields
* Pixel dinosaur decorations
* Calculate button

Content:

Title:
"DinoBurn Counter"

Subtitle:
"How many dinosaurs did your trip burn?"

Inputs:

* Distance travelled
* Fuel consumption

Button:
"Calculate Dino Burn"

---

## 2. Results Page

Displays:

Trip summary

Animated dinosaurs

Results list

Example:

"You burned the fossil equivalent of"

* 2.3 Brachiosaurus
* 36 T-Rex
* 214 Sauropelta
* 21,466 Velociraptors

Share buttons:

* Twitter / X
* copy result link

---

## 3. Science Page

Title:

"The Science Behind DinoBurn"

Content includes:

Reference to the study:

Jeffrey S. Dukes (2003)

*Burning Buried Sunshine: Human Consumption of Ancient Solar Energy*

Published in *Climatic Change*.

Explanation:

The research estimates that fossil fuel represents extremely compressed ancient biological energy accumulated over millions of years.

The DinoBurn calculator uses a simplified interpretation of this research to illustrate the **enormous amount of ancient life required to produce modern fossil fuels**.

---

# Disclaimer

Include the following statement on the science page and footer:

"Fossil fuels are primarily formed from ancient marine microorganisms, plants, and plankton buried millions of years ago. Dinosaurs contributed very little to fossil fuel formation. This project uses dinosaurs as a playful metaphor to help visualize the scale of fossil fuel consumption."

---

# Non-Functional Requirements

Performance:

* Page loads under 2 seconds
* Animation under 5 seconds

Compatibility:

* Desktop
* Mobile
* Tablet

Accessibility:

* clear numeric outputs
* alt text for sprites

---

# Tech Stack (Suggested)

Frontend

* Next.js
* React
* TailwindCSS

Animation

* CSS animations
* GSAP (optional)

Map integration (future)

* Mapbox
* Google Maps API

Hosting

* Vercel

---

# MVP Scope

MVP will include:

* Manual distance input
* Manual fuel consumption input
* Dinosaur conversion calculation
* Pixel-art dinosaur display
* Calculation animation
* Science page
* Disclaimer

Excluded from MVP:

* Map route input
* Vehicle database integration
* Social share cards
* advanced animations

---

# Success Metrics

* Total site visits
* Calculation completions
* Average time on site
* Social shares

---

# Future Features

* Map-based trip input
* Car make/model selector
* animated dinosaur extinction events
* shareable "Dinosaur Burn Report"
* leaderboard of largest trips

---
