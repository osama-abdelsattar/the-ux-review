# The UX Review - Neo-Brutalism Blog Platform

The UX Review is a modern, bold blog platform designed for publishing tech, design, culture, and tutorial insights. The website utilizes a high-contrast **Neo-Brutalism** design system, combining thick black borders, raw flat colors, harsh retro shadows, and sharp typography (`Exo` font) to create a striking layout.

## Features

- **Neo-Brutalism Aesthetic:** Fully realized custom UI featuring 3D-effect brutalist buttons, custom-angled cards, and high-contrast styling.
- **Dynamic Content Layouts:** Includes dedicated sections for featured articles, chronological updates, and a stylized "Trending Items" counter.
- **Author Spotboards:** Custom grid cards showcasing author profiles, bios, and internal/external references.
- **Community & Newsletter Subscription:** Integrated sleek brutalist forms for capturing user emails alongside distinct feature lists.
- **Modular CSS Architecture:** The stylesheets are strictly partitioned to maximize maintainability, cleanly separating structural configurations from global system tokens.

## Tech Stack

- **Markup:** HTML5 (Clean semantic structure)
- **Styling:** CSS3 (Variables, Modular Architecture, Transitions)
- **Design Paradigm:** Neo-Brutalism & Fluid Grid Layouts

## Project Structure

- `index.html` - The core structure of the blogging platform.
- `css/main.css` - Initializes configuration roots, core button utilities, and transitions.
- `css/global.css` - Houses typography setups, color tokens, and utility responsive utility grid structures (`md-`, `lg-`, `xl-` prefixes).
- `css/header.css`, `hero.css`, `articles.css`, `authors.css`, `community.css`, `footer.css` - Feature-specific decoupled styles.
- `css/media.css` - Handles screen-specific view adjustments for flawless presentation on tablets and handheld devices.
