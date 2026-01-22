# MMS Prize Scoring

A web application for scoring presentations at the Manchester Medical Society prize events.

**Warning: No data is saved or stored. Do not refresh the page during a scoring session or all data will be lost.**

## Features

- Configure number of judges and presenters
- Score presenters across 7 domains (0-3 scale):
  - Quality/Originality of Idea
  - Scientific Content
  - Clinical Relevance of Content
  - Quality of Presentation
  - Slides
  - Questions
  - Effort
- Automatic calculation and ranking by average score
- Responsive design for desktop and mobile
- Domain-level breakdowns in results

## Testing

Press `Ctrl+T` or `Alt+T` to show a randomise button that fills in random scores for testing.

## Tech Stack

- Vue 3 (Composition API)
- Vite
- Tailwind CSS v4

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```
