# Harry Spelling — Spec

A spelling-practice game for one kid, with a light wizard-school theme.

## Platform
- A single web page (`index.html`), no install, no server, no external APIs.
- Works on laptop and iPad (Safari). Words are spoken with the browser's built-in
  speech synthesis (Web Speech API). Prefer an American English voice, choosing Ava (Enhanced/Premium) or another
  high-quality voice when it's installed.
- Data is saved in the browser (localStorage) on that device.

## Word lists
- Multiple **named lists** (e.g. "Week 12").
- An **"Enter Words"** button creates a new list: a name plus 10–20 words
  (one per line or comma-separated). 10–20 is a guideline; the page warns but allows other counts.
- The **most recently used/created list** is shown by default; others can be selected.
- List names must be unique (ignoring upper/lower case). The default name gets a number if needed.
- Lists can be edited (keeping progress for unchanged words) and deleted.
- Confirmations ("Delete this list?") use an in-page dialog, not browser popups, which can be blocked.

## Practice
1. Press **Start practice**. The app says a word aloud; the kid types it and presses Enter.
2. A **Hear it again** button repeats the word.
3. **Correct:** positive feedback, then the next word.
4. **Wrong:** the correct spelling is shown, and the kid must type it correctly
   while looking at it before moving on. (This retyping doesn't count as a trial.)
5. Checking ignores upper/lower case and extra spaces.

## Learning rules
- A word that is spelled right **3 times in a row** is marked **learned**.
- Learned words **drop out** of practice completely (for now).
- Word choice is **random, weighted towards recently missed words**. The same word is not
  asked twice in a row unless it's the only one left.
- Practice ends when **every word is learned**, or when the kid stops (a **Finish** button).

## Progress view
- For each word, show the number of **correct** and **incorrect** trials, plus the current streak toward 3.
- Colour coding by status:
  - **Not started** — grey (no trials yet)
  - **Needs work** — red (most recent attempt wrong / more misses than hits)
  - **Pretty good** — amber (current streak of 1–2)
  - **Learned** — green/gold (3 in a row)

## Theme
- Wizard-school feel made from fonts, colours, emoji and wording only (no film imagery):
  parchment page, house colours, serif display font.
- **The Sorting:** on first visit the kid picks a house. It can be changed later ("change house").
  The house sets:
  - the colour theme (Gryffindor red/gold, Slytherin green/silver,
    Ravenclaw blue/bronze, Hufflepuff yellow/black)
  - the crest shown next to the title (🦁 🐍 🦅 🦡)
  - the head of house (McGonagall, Snape, Flitwick, Sprout), drawn as an emoji portrait,
    who greets the kid and reacts to right and wrong answers in their own style.
- Words are "spells", the list is a "spellbook"; correct answers earn points for the house.

## Points and pets
- Each correct answer (not the retype after a mistake) earns **10 points**. Points are saved
  immediately and add up across sessions and lists. The total is shown on the home screen and during practice.
- When this feature was added, the starting balance was 10 points for every correct answer already recorded.
- **The Magical Menagerie** (the "Get a pet" button) sells pets for points:
  toad 🐸 100, cat 🐈‍⬛ 250, owl 🦉 350. Each pet can be bought once; buying one spends the points.
- Owned pets are shown on the home screen next to the points.
- The end-of-session screen shows the total and how many more points are needed for the next pet.
- Resetting a list's progress doesn't change points or pets.
- Celebration message when a whole list is learned.

## Out of scope for now
- Multiple kids/profiles, syncing between devices, recorded audio,
  "use it in a sentence", review of learned words.
