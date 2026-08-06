# Food Recipe App

A recipe browsing app built with React and Vite. Users can search recipes, view recipe details, and save recipes to a favorites list.

## Features

- Search recipes from the Forkify API
- Browse recipe cards on the home page
- View full recipe details, including ingredients
- Add or remove recipes from favorites
- Navigate with React Router

## Tech Stack

- React 18
- React Router DOM
- Vite
- Tailwind CSS

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Install

```bash
npm install
```

### Run locally

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

## App Routes

- `/` - Home page with recipe search results
- `/favorites` - Saved favorite recipes
- `/recipe-item/:id` - Recipe details page

## Data Source

This app fetches data from the Forkify API:

- Search endpoint: `https://forkify-api.herokuapp.com/api/v2/recipes?search=...`
- Details endpoint: `https://forkify-api.herokuapp.com/api/v2/recipes/:id`

## Project Structure

- `src/components` - Reusable UI pieces
- `src/context` - Global app state
- `src/pages` - Route-based pages
- `src/App.js` - Main route setup
- `src/main.jsx` - Application entry point
