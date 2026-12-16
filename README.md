# AI Agent Office

A 3D virtual office where six AI executives work at their desks and walk to a central meeting room when you enter an agenda and convene a meeting. The discussion appears as live meeting minutes beside the scene.

## Features

- 3D office built with Three.js: executive work zone, central meeting room and lobby
- Camera views: Overview, Walk around, Meeting room, Executive zone, Lobby
- Walk mode with arrow keys or WASD (on-screen pad on phones)
- Six executives: Ava (Chief of Staff), Leo (Strategy), Mia (Marketing), Kai (Engineering), Noah (Finance), Zoe (Design)
- Live meeting minutes with copy and reset
- After each meeting, decisions become tasks on a task board (To do, Doing, Done)
- Start work: owners walk to their desks and produce real results (Gemini or Claude), shown with a badge above each desk
- Review meeting: executives discuss the results, then the next round of tasks is created
- Meeting history saved in the browser, with Word and PDF export
- Languages: English (default), Korean, Spanish, Japanese, Chinese

## Meeting modes

- **Demo:** prewritten sample lines, no key needed.
- **Gemini:** open "AI mode", paste a Gemini API key (free at https://aistudio.google.com/apikey), press "Test key" to load the models your key can use, and pick one. Each executive is a separate Gemini call that reads the discussion so far, so they react to each other. The key is stored only in your browser (localStorage) and is sent only to Google's Gemini API.
- **Claude:** works only when the page runs as a Claude artifact.

All six executives use the same Gemini model; each one gets its own role instructions.

## Run

Open `index.html` in a browser, or turn on GitHub Pages for this repository.
