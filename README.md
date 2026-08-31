# Family Tree (Gia Phả)

<div align="center">
  <img width="1200" height="475" alt="Family Tree project banner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

An interactive, browser-based family tree for exploring multiple generations and recording profile details for individual family members. The interface is written in Vietnamese and presents the tree on a pannable, zoomable canvas with automatic hierarchical layout.

This repository contains a client-side React application. The family structure is defined in source code, while editable profile details are stored locally in the visitor's browser.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [How the application works](#how-the-application-works)
- [Technology stack](#technology-stack)
- [Getting started](#getting-started)
- [Available scripts](#available-scripts)
- [Using the application](#using-the-application)
- [Customizing the family tree](#customizing-the-family-tree)
- [Profile data and persistence](#profile-data-and-persistence)
- [Project structure](#project-structure)
- [Build and deployment](#build-and-deployment)
- [Current limitations](#current-limitations)
- [Privacy considerations](#privacy-considerations)
- [Troubleshooting](#troubleshooting)
- [Project origin](#project-origin)
- [License](#license)

## Overview

Family Tree visualizes paternal and maternal branches as a connected graph. Family members are grouped into cards, couples can share a card, and generations are arranged from top to bottom. The central family and important branch connections use distinct visual treatments to make a large tree easier to follow.

The application is designed around two kinds of information:

1. **Tree structure** — names, roles, genders, family groups, and relationships are declared in `src/data/familyTree.ts`.
2. **Editable profiles** — photos, dates, biographies, and achievements are entered through the interface and saved to browser `localStorage`.

This separation keeps the graph definition predictable while allowing each browser to maintain its own profile notes without a server or database.

## Features

- **Interactive family tree canvas** powered by React Flow.
- **Automatic top-to-bottom graph layout** calculated with Dagre.
- **Pan, zoom, fit-view, and canvas controls** for navigating a large tree.
- **Responsive interface** with a collapsible information and filter panel on smaller screens.
- **Custom family cards** that support individuals, couples, roles, gender styling, and central-family emphasis.
- **Smooth relationship lines** with custom colors, animation, and dashed styling where configured in the data.
- **Name search** that highlights matching family members while dimming non-matching cards.
- **Profile-completeness filters** for members who already have a biography or birth date.
- **Profile sidebar** for viewing and editing information about a selected person.
- **Local photo uploads** displayed as profile images.
- **Editable birth date, death date, biography, and achievements fields**.
- **Browser-local persistence** for profile edits.
- **First-visit guided tour** explaining canvas navigation, filtering, profile selection, and controls.
- **In-memory connection editing** through React Flow connection handles.

## How the application works

### Graph initialization

`src/data/familyTree.ts` exports the initial nodes and edges. When the application module loads, `getLayoutedElements` passes that graph to Dagre. Dagre calculates positions using a top-to-bottom direction, after which React Flow renders the positioned nodes and relationship edges.

### Family cards

Each React Flow node uses the custom `FamilyNode` component. A node can contain one or more people and may be marked as:

- a couple;
- part of the central family;
- a labeled generation or family group.

Selecting a person's name or portrait opens the profile sidebar for that person's stable ID.

### Filtering

`FilterContext` stores three filter values:

- a name search term;
- whether a biography must exist;
- whether a birth date must exist.

Filters do not remove nodes from the graph. Instead, non-matching people and cards are visually dimmed, preserving the surrounding family relationships and layout.

### Profiles

`ProfileContext` manages the currently selected person and a record of editable profiles. Profile edits are saved under the `familyProfiles` key in `localStorage`. The guided-tour completion state is stored separately under `tourCompleted`.

No API, authentication system, or remote persistence layer is used by the current application interface.

## Technology stack

| Technology | Purpose |
| --- | --- |
| React 19 | Component-based user interface and state |
| TypeScript | Typed application code and compile-time checking |
| Vite 6 | Development server and production build |
| Tailwind CSS 4 | Utility-first styling |
| React Flow / XYFlow | Interactive node-and-edge canvas |
| Dagre | Hierarchical graph layout |
| React Joyride | First-visit product tour |
| Lucide React | Interface icons |
| clsx and tailwind-merge | Conditional and conflict-aware class composition |

The package manifest also includes dependencies inherited from the project environment. The table above lists the technologies directly used by the current client application.

## Getting started

### Prerequisites

Install:

- [Node.js](https://nodejs.org/)
- npm, which is included with Node.js
- Git, if you want to clone the repository

No particular Node.js version is declared in this repository.

### Installation

```bash
git clone https://github.com/EquilByte/giapha-su1.git
cd giapha-su1
npm install
```

### Start the development server

```bash
npm run dev
```

The development script starts Vite on port `3000` and listens on `0.0.0.0`. Open the local address shown in the terminal.

### Environment configuration

`vite.config.ts` reads `GEMINI_API_KEY` and defines it as `process.env.GEMINI_API_KEY` for compatibility with the original AI Studio project environment. The current application source does not call the Gemini API, so the family-tree interface itself does not require an API key.

Do not expose a private API key in a public client-side deployment. Any value compiled into browser JavaScript should be treated as visible to visitors.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port 3000 |
| `npm run build` | Create an optimized production build in `dist/` |
| `npm run preview` | Serve the production build locally for inspection |
| `npm run lint` | Run TypeScript checking with `tsc --noEmit` |
| `npm run clean` | Remove the generated `dist/` directory |

Despite its name, the `lint` script currently performs a TypeScript check rather than running ESLint.

## Using the application

### Navigate the tree

- Drag an empty area of the canvas to move around.
- Scroll or use a two-finger gesture to zoom.
- Use the React Flow controls to zoom in, zoom out, or fit the tree to the viewport.
- On a first visit, follow or skip the Vietnamese guided tour. The browser remembers that choice.

### Search and filter

Use the panel in the upper-left corner to search by name. Search matching is case-insensitive. The two checkboxes can narrow the visual focus to people whose local profile contains a biography or birth date.

The full graph remains visible so a match retains its relationship context.

### View and edit a profile

Select a person's portrait or name to open the right-hand profile sidebar. Choose **Chỉnh sửa** to update the available fields, then choose **Lưu thay đổi** to save them locally.

A profile can contain:

- a photo;
- a birth date;
- a death date;
- a short biography;
- notable achievements.

Selecting a photo reads the file in the browser and stores it as a data URL together with the rest of the profile.

## Customizing the family tree

The tree is currently source-driven. To change its members or relationships, edit `src/data/familyTree.ts`.

### Add a person or family group

Add an object to `initialNodes`. Each person needs a unique `id`; that ID is also used to associate browser-stored profile details with the person.

```ts
{
  id: 'n_example_family',
  type: 'family',
  data: {
    label: 'Example generation',
    isCouple: true,
    people: [
      {
        id: 'example_person_one',
        name: 'Example Person',
        role: 'Family role',
        gender: 'M',
      },
      {
        id: 'example_person_two',
        name: 'Another Person',
        role: 'Family role',
        gender: 'F',
      },
    ],
  },
  position: { x: 0, y: 0 },
}
```

The declared position can remain at `{ x: 0, y: 0 }` because Dagre calculates the rendered position during initialization.

Supported person fields are:

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | Yes | Stable identifier used by nodes and profiles |
| `name` | Yes | Display name and search value |
| `role` | No | Relationship or role shown below the name |
| `gender` | No | `M` or `F`, used by the current card styling |
| `isMain` | No | Adds emphasis to a central person |

Supported node-data fields include `people`, `label`, `isCenter`, and `isCouple`.

### Add a relationship

Add an edge to `initialEdges` using the node IDs as `source` and `target`:

```ts
{
  id: 'e_example_relationship',
  source: 'n_parent_group',
  target: 'n_child_group',
}
```

Edges may also specify React Flow properties such as `animated` and `style`, as demonstrated by the existing data.

### Change layout spacing or direction

The automatic layout configuration lives in `src/utils/layout.ts`. The current defaults are:

- direction: top to bottom (`TB`);
- node width: `280`;
- node height: `140`;
- horizontal node separation: `80`;
- rank separation: `120`.

If card dimensions or content density change substantially, update these measurements so Dagre can reserve appropriate space.

### Change visual styling

- Global font and page behavior: `src/index.css`
- Canvas, panels, and tour: `src/App.tsx`
- Person and couple cards: `src/components/FamilyNode.tsx`
- Search and filters: `src/components/FilterPanel.tsx`
- Profile drawer: `src/components/ProfileSidebar.tsx`

## Profile data and persistence

The application does not write profile edits back to the repository. It stores them in the current browser only.

| Data | Storage key | Persistence |
| --- | --- | --- |
| Edited profiles and uploaded photos | `familyProfiles` | Current browser and origin |
| Guided-tour completion | `tourCompleted` | Current browser and origin |
| Connections added through the canvas | None | Current page session only |
| Family nodes and relationships | Source files | Included in the deployed build |

Consequences of this design:

- opening the app in a different browser or on another device does not transfer edits;
- clearing site data removes locally saved profiles and tour state;
- changing the deployment origin creates a separate `localStorage` namespace;
- large uploaded images may consume the browser's storage quota;
- source-code changes are required to permanently publish a revised family structure.

## Project structure

```text
.
├── index.html
├── metadata.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── src
    ├── App.tsx
    ├── main.tsx
    ├── index.css
    ├── components
    │   ├── FamilyNode.tsx
    │   ├── FilterPanel.tsx
    │   └── ProfileSidebar.tsx
    ├── context
    │   ├── FilterContext.tsx
    │   └── ProfileContext.tsx
    ├── data
    │   └── familyTree.ts
    └── utils
        ├── cn.ts
        └── layout.ts
```

## Build and deployment

Create a production build with:

```bash
npm run build
```

Vite writes the generated static assets to `dist/`. Test that output locally before deployment:

```bash
npm run preview
```

Because the current application is client-side, the generated assets can be hosted by a static-site platform. Review the privacy notes below before publishing family information or profile photos.

## Current limitations

The present implementation intentionally stays small and browser-local:

- family members and relationships cannot be permanently added or removed through the UI;
- editable profiles are not synchronized between devices;
- there is no backend, account system, or access-control layer;
- uploaded profile images are stored as data URLs rather than optimized files;
- runtime connections created with node handles disappear after a refresh;
- tree layout is calculated from the initial source data and is not recalculated after every interactive change;
- there is no import, export, or backup interface for profile data;
- no automated test suite is configured;
- the application UI is currently written in Vietnamese.

These constraints are important when deciding whether to use this project only as a personal visualization or to extend it into a shared family archive.

## Privacy considerations

The repository's family-tree source contains personal names and relationship information. The project is currently public, so information committed to it can be viewed and copied by others.

Before adding dates, biographies, achievements, or photographs to source control or a public deployment:

- obtain permission from the people represented where appropriate;
- avoid publishing sensitive identifying details;
- remember that removing data from the latest version does not necessarily remove it from Git history;
- use access controls if the intended audience is limited to family members.

Profile edits made through the current UI stay in the browser and are not uploaded by this application. However, anyone with access to that browser profile and site origin may be able to view the stored information.

## Troubleshooting

### Port 3000 is already in use

Stop the process using port 3000 or run Vite with a different port:

```bash
npm run dev -- --port 3001
```

### Profile changes disappeared

Confirm that the application is being opened from the same browser and the same origin as before. Private-browsing sessions, cleared site data, or a changed hostname or port can result in a different or temporary storage area.

### A new node is not connected

Adding a node does not create a relationship automatically. Add a corresponding entry to `initialEdges` and verify that its `source` and `target` values exactly match existing node IDs.

### Layout overlaps after card changes

Update `nodeWidth`, `nodeHeight`, `nodesep`, or `ranksep` in `src/utils/layout.ts` to match the revised card size and graph density.

### Type checking fails

Run:

```bash
npm run lint
```

Then inspect the reported TypeScript file and line. This project uses bundler-style module resolution and allows JavaScript, but application files are primarily TypeScript and TSX.

## Project origin

The repository was created from a Google AI Studio app project. The original project link retained by the repository is:

[View the app in Google AI Studio](https://ai.studio/apps/5a913760-cefb-4659-8eb1-81179d33c15d)

## License

No license file is included in this repository. Do not assume permission to copy, modify, or redistribute the project beyond the rights provided by GitHub's terms and applicable law.
