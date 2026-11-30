# MyQuiz

MyQuiz is a responsive React quiz app for practicing programming concepts. It includes a four-slide intro carousel, 13 categories, DSA Mixed and Category-wise modes, three difficulty levels, answer feedback, results, local high scores, theme selection, and optional sound.

## Start the app

```sh
pnpm install
pnpm dev
```

Open the local URL printed by Vite. To create a production build, run `pnpm build`.

## Project layout

- `src/components/` — reusable screen and UI components
- `src/data/categories.js` — categories, DSA topics, and difficulty labels
- `src/data/questions.js` — separate question bank and selection helpers
- `src/styles/global.css` — Clean Dark and Neon Dark themes and responsive styling
- `src/App.jsx` — screen flow, quiz state, preferences, and high-score persistence
