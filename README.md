# Mandir Darshan

**Mandir Darshan** is a visual temple-discovery gallery featuring sacred places of worship across India and beyond. It brings temple photographs, names, locations, and short descriptions together in a searchable, bilingual-friendly browsing experience.

The repository is named `MandirDharshan`, while the application is presented as **Mandir Darshan**.

## Overview

The application contains a curated collection of **170 temple entries**. Each entry includes a temple image, its name, geographical location, and a short description in English and Hindi.

Visitors can browse the gallery, search for temples by name, location, or descriptive text, and open an individual temple card to view its larger image and details.

## Features

- **Temple gallery:** Browse a collection of temples and pilgrimage sites from different regions.
- **Search:** Find entries by temple name, location, or description. Search is performed as the user types.
- **Detailed view:** Select a gallery card to open a modal containing a larger image, temple name, location, and description.
- **Light and dark themes:** Switch between the two themes using the navigation-bar control.
- **Theme persistence:** The selected theme is saved in browser `localStorage` and restored on subsequent visits.
- **Responsive layout:** The gallery uses a flexible CSS grid, while the detail modal adapts to smaller screens.
- **Image optimisation for browsing:** Gallery images use lazy loading.
- **Bilingual descriptions:** Temple descriptions include English and Hindi text.
- **Respectful disclaimer:** The footer acknowledges that temple information and images may contain inaccuracies and expresses respect for religious beliefs.

## Interface

The interface is organised into three main areas:

1. **Navigation bar** — application identity and theme switch.
2. **Hero and search section** — title, introductory subtitle, and temple search.
3. **Temple gallery and detail modal** — image cards with location labels, plus an expanded view for a selected temple.

## Technology Stack

| Technology | Usage |
| --- | --- |
| React 18 | Component-based user interface |
| JavaScript (JSX) | Application logic and temple data |
| React DOM | Rendering the React application |
| CSS3 | Themes, responsive grid, cards, modal, transitions, and visual styling |
| Browser localStorage | Persisting the selected theme |
| Babel Standalone | Transforming JSX in the browser |
| Firebase Hosting | Static hosting configuration |

React, React DOM, and Babel Standalone are loaded through CDN script references in `index.html`. The current repository does not use a bundled npm/Vite build configuration.

## Project Structure

```text
MandirDharshan/
├── App.jsx          # Temple data, search, theme state, gallery, and detail modal
├── App.css          # Layout, responsive styling, themes, cards, and modal
├── index.html       # HTML entry point and CDN script references
├── favicon.svg      # Browser tab icon
├── public/          # Temple photographs used by the gallery
├── firebase.json    # Firebase Hosting configuration
└── .firebaserc      # Firebase project association
```

## Run Locally

Because the application loads React and Babel from external CDNs, an internet connection is required when opening it.

1. Clone the repository:

   ```bash
   git clone https://github.com/ishanmall/MandirDharshan.git
   cd MandirDharshan
   ```

2. Start a local static web server from the repository root. For example, with Python:

   ```bash
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in your browser.

## Deployment

The repository includes a `firebase.json` configuration for Firebase Hosting, with the repository root configured as the public directory.

To deploy using the Firebase CLI:

```bash
firebase login
firebase use mandir-dharshan
firebase deploy --only hosting
```

Make sure the Firebase CLI is installed and that your account has access to the configured Firebase project.

## Data and Content

Temple information is currently maintained in the `templeData` array inside `App.jsx`. Each record contains:

- `file` — image filename under the `public/` directory
- `name` — temple display name
- `loc` — location text
- `desc` — English and Hindi description separated by a delimiter

To add or edit an entry, update the corresponding data record and ensure its image file exists in `public/`.

## Notes

- Temple descriptions and location details are presented for general informational and devotional browsing. They should not be treated as an authoritative source for pilgrimage arrangements, opening hours, travel conditions, or historical research.
- The project is a gallery and discovery interface; it does not currently provide live maps, route planning, booking, or real-time temple information.
- Images and descriptions should be reviewed for accuracy and appropriate usage when the collection is updated.

## Author

**Ishan Mall**

- GitHub: [@ishanmall](https://github.com/ishanmall)
- Repository: [MandirDharshan](https://github.com/ishanmall/MandirDharshan)
