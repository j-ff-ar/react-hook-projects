# React Hook Projects Monorepo

This repository contains three separate projects in one GitHub repo:

- `food-recipe-app`
- `hook-projects`
- `weather-app`

Each app has its own dependencies, source files, and Vite setup.

## Folder Structure

- `food-recipe-app/` - recipe browsing app
- `hook-projects/` - React hooks practice project
- `weather-app/` - weather app

## Working With The Apps

Install dependencies inside the app you want to run:

```powershell
cd food-recipe-app
npm install
npm run dev
```

Use the same pattern for `hook-projects` or `weather-app`.

## Push To GitHub

From the repository root:

```powershell
git add .
git commit -m "Initial monorepo with three projects"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
