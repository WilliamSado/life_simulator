# Cyber Desire Life Simulator 🔞

[![License](https://img.shields.io/badge/license-MIT-purple.svg)](LICENSE)
[![Category](https://img.shields.io/badge/Genre-Life%20Simulation-ff4081.svg)]()
[![Content-Warning](https://img.shields.io/badge/Content--Warning-NSFW%20%2F%20Adult-red.svg)]()

A text-based, heavy-decompression life simulator developed entirely on the frontend using JavaScript (ES6 Modules). In this absurd, magical, and darkly humorous cyber world, you will start from age zero and struggle to survive—or blissfully ascend—through multiple branching storylines filled with desire, underground industries, adult humor (NSFW), and hardcore reality checks.

> **⚠️ WARNING:** This project contains a significant amount of adult humor, suggestive (NSFW) tropes, dark comedy, and mature themes. If you are under 18 or sensitive to these topics, please exit now.

---

## 🏗️ Project Architecture

The project adopts a clean **Separation of Concerns (Decoupling)** design between data and logic, structured as follows:

```text
├── life_simulator.html   # Main game page (HTML structure, cyber-noir CSS style, and core runtime engine logic)
├── talents/talentsData.js        # Initial talent database
└── events/events.js             # Independent event configuration file (childhood, youth, adult NSFW, and death endings)
```

## 🚀 Quick Start / Local DeploymentBecause 

this project utilizes native JavaScript ES6 Modules (type="module"), running the HTML file directly by double-clicking it will cause console errors or fail to load data due to browser security policies (CORS). Please use one of the following methods to spin up a local server:

### Method 1: 
```
    VS Code Extension (Highly Recommended)Open the project folder in VS Code.
    Install the Live Server extension.
    Right-click life_simulator.html and select Open with Live Server to start playing.
```

### Method 2: 
```
    python -m http.server 8000
    Then, visit http://localhost:8000/life_simulator.html in your browser.
```

### Method 3: 
```
    npm install -g http-server
    http-server .
```

## 🛠️ Modding: How to Customize Events?

You can easily add your own high-energy scripts inside events.js. The game engine automatically passes the player data and the triggeredEvents collection when executing the nextYear() loop.

### 1. Adding a Standard Static / Suggestive
```
{ 
        id: 317, 
        text: "【Custom Order】Texture", 
        trigger: (p) => p.chr > 6, // Trigger threshold: Charm must be greater than 6
        nsfw: true, // Tagged as NSFW; the log text will highlight in pink
        effect: { mny: 4 } // Event consequence: Money +4
}
```

### 2. Adding Complex Gender / Context-Linked Events
By using anonymous functions, you can implement precise gender segregation or dynamic text adjustments:
```
{ 
    id: 323, 
    text: (p, triggeredEvents) => {
        const isBoy = triggeredEvents.has(101); // 101 is the initial boy event ID
        const boss = isBoy ? "Sugar Mommy" : "Sugar Daddy";
        return `【Favored by ${boss}】${boss} `;
    },

    trigger: (p, triggeredEvents) => triggeredEvents.has(101) && p.chr > 8, 
    nsfw: true,
    effect: { mny: 6, int: -1 }
}
```

## 📝 Event Property Configuration Guide

Each event object in your `events.js` file supports the following optional fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `Number` | Unique event ID (Do not duplicate). |
| `text` | `String` / `Function` | The event description. Supports `(player, triggeredEvents)` to dynamically switch text based on attributes or gender. |
| `trigger` | `Function` | Condition checker. The event only enters the random pool when it returns `true`. Supports dual parameters `(player, triggeredEvents)` for gender limits. |
| `prob` | `Number` | For rare events. Random trigger probability (e.g., `0.1` means a 10% chance to trigger even if conditions are met). Defaults to 100% participation if omitted. |
| `nsfw` | `Boolean` | Toggles mature content tags. If `true`, the UI automatically applies a special highlight style to the log. |
| `effect` | `Object` | Attribute rewards or penalties, such as `{ mny: -2, str: 1 }`. The engine automatically keeps attributes clamped to a minimum of 0. |


## ⚖️ License

#### This project is open-source and licensed under the MIT License. Feel free to modify, expand the storyline, enrich the preference systems, or redistribute it as you wish, provided the original authorship credits are retained.
