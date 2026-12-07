## neolist

Material 3 to-do list with nested checklists, AI sub-task suggestions and Firebase cloud sync.

- Live app: https://sairohitp.github.io/neolist/
- Project page: https://sairohitp.github.io/neolist/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Tasks with nested checklists
- AI-suggested sub-tasks
- Cloud sync and sign-in with Firebase

### Tech stack

React, TypeScript and Vite, with Firebase and the Gemini API.

Features that call the Gemini API need a key. Create one in Google AI Studio and add `GEMINI_API_KEY=your-key` to a `.env.local` file before running locally. The hosted build runs without a key, so AI features there show an error or stay empty.

### Run locally

| Task | Command |
|---|---|
| Install | `npm install` |
| Run the dev server | `npm run dev` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `App.tsx` | File |
| `LICENSE` | License |
| `components` | UI components |
| `hooks` | Folder |
| `index.html` | App entry page |
| `index.tsx` | File |
| `metadata.json` | File |
| `package.json` | npm scripts and dependencies |
| `services` | Folder |
| `tsconfig.json` | File |
| `types.ts` | File |
| `vite.config.ts` | File |

### License

See [LICENSE](LICENSE).
