# LearnArea

Upload a PDF and study it by playing. LearnArea sends the document to Google Gemini, gets back 15 multiple-choice questions that rise in difficulty, and turns them into quiz games.

![LearnArea game selection screen](docs/screenshot.png)

## Game modes

| Mode | How it works |
| --- | --- |
| **Who Wants to Be a Millionaire?** | 15 questions, a points ladder and three lifelines: 50:50, audience poll and hint |
| **Flashcard Battle** | Flip the card and check yourself (active recall) |
| **Time Quiz** | 20 seconds per question |
| **Death Match** | 7 seconds per question, one wrong answer ends the run |
| **Focus Forest** | A focus timer (25 to 60 minutes) that grows a tree. No PDF needed |

Playing earns points and badges, and points unlock color themes, backgrounds, fonts and titles. The interface is available in Turkish and English, with dark and light themes.

## How question generation works

1. The browser posts the PDF (up to 20 MB) to `/api/generate-questions`.
2. The server passes it to `gemini-2.5-flash` with a prompt that allows only facts from the document.
3. The JSON that comes back is validated before it reaches a game, so malformed questions are rejected.

The Gemini key stays on the server. Profiles, points and badges are kept in the browser's `localStorage`; there are no accounts.

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Google Gemini API

## Run it locally

You need Node.js 20.9 or newer and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/InciAbacioglu/learnarea.git
cd learnarea/ai-quiz-games
npm install
echo "GOOGLE_AI_API_KEY=your-key" > .env.local
npm run dev
```

Then open http://localhost:3000. The app lives in `ai-quiz-games/`.

## Background

LearnArea grew out of a hackathon prototype, [alti-hackathon](https://github.com/InciAbacioglu/alti-hackathon), which had only the Millionaire mode.
