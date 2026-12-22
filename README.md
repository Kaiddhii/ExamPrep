# Mock Test App (PWA)

A lightweight, responsive mock MCQ test web app with a dashboard, pre-test instructions, distraction-free timed exam mode, color-coded question palette, results analytics (Chart.js donut chart & topic accuracy bars), expandable explanations, `localStorage` persistence, and **installable offline PWA support**.

No build step is required—it runs directly on GitHub Pages.

## Repository Files

- `index.html` — Self-contained app with all tests, UI, logic, and service worker registration
- `manifest.webmanifest` — Web app manifest for installing to phone/desktop home screens
- `sw.js` — Service worker that caches the app shell and CDN assets for offline use
- `icons/icon-192.png` & `icons/icon-512.png` — Minimal app icons for install prompts
- `.nojekyll` — Tells GitHub Pages to serve static files directly
- `.gitignore` — Standard OS/editor ignore rules

## Included Tests

- **Management (Subject Code 22509)** — 7 tests, 67 MCQs total (`+1 / 0`, no negative marking):
  - CO1 – LO1: Concept & Importance of Management (10 questions)
  - CO1 – LO2 (Part 1): Principles & Levels of Management (10 questions)
  - CO1 – LO3 (Part 1): Functions of Management (10 questions)
  - CO1 – LO3 (Part 2): Functions of Management (2 questions — Q7 & Q8 readable in source PDF)
  - CO1 – LO4 (Part 1): Organisation Structure (10 questions)
  - CO1 – LO4 (Part 2): Organisation Structure (15 questions)
  - CO1 – LO5: Managerial Skills & Functional Areas (10 questions)

## Deploy to GitHub Pages

1. Create a new repository on GitHub.
2. Upload all contents of this folder to the root of your repository, or push via Git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Mock Test PWA"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. Go to **Settings → Pages** in your GitHub repository.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## Updating Cached Files

Whenever you add new MCQs or edit `index.html`, bump `CACHE_NAME` in `sw.js` (e.g., from `'mock-test-cache-v1'` to `'mock-test-cache-v2'`) so returning users automatically receive the latest version.

## Adding Your Own Subjects & MCQs

Open `index.html` and add a new object to the `MOCK_TESTS` array:

```js
{
  id: 'unique-test-id',
  title: 'Test Title',
  category: 'Subject Name',
  difficulty: 'Easy', // 'Easy' | 'Medium' | 'Hard'
  durationMinutes: 15,
  marksCorrect: 1,
  marksIncorrect: 0, // Use -1 for negative marking
  description: 'Short description of the test.',
  questions: [
    {
      id: 'q1',
      topic: 'Topic Tag',
      question: 'Your question text?',
      options: ['Option A', 'Option B', 'Option C', 'Option D'],
      correctIndex: 0, // 0 = A, 1 = B, 2 = C, 3 = D
      explanation: 'Step-by-step explanation shown in the results review.'
    }
  ]
}
```
