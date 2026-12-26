# AlgoDeck

Save a coding problem, write down the idea that helped you solve it and find both again when you revise. [AlgoDeck](https://algodeck.vercel.app/) keeps a question library and study notes under one Google account.

![AlgoDeck sign-in page showing notes, questions and progress tracking](docs/screenshots/home.png)

## Start a practice set

1. Choose **Sign in with Google** and open **Questions**.
2. Select **New Folder** and give it a topic, such as **Arrays**. Use a subfolder for a narrower technique like **Two pointers**.
3. Choose **New Question**. Enter the title and problem link, then set the difficulty and add tags.
4. Follow the saved link to solve the problem on its original platform. Check it off when you finish. The folder counts show how much of the set you’ve completed.

### Keep a solution note

Open **Notes**, create a folder and choose **New Note**. Try writing down the condition that tells you which pointer to move. Pin the note to keep it near the top of the folder for your next practice session.

## Where your work goes

The React client sends notes, question links, folders and completion updates to an Express API. MongoDB stores the records for your account. The dashboard brings recent activity and progress together.

## Run locally

Use Node.js 22.18 or newer, npm, MongoDB and a Google OAuth web client.

1. Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`.
2. In the backend file set `MONGODB_URI`, `JWT_SECRET`, `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Register `http://localhost:5000/api/auth/google/callback` as the Google redirect URI.
3. Use `http://localhost:5173` for `FRONTEND_URL` and `http://localhost:5000/api` for the frontend’s `VITE_API_URL`.

From the repository root, start the API.

```sh
cd backend
npm ci
npm run dev
```

Open a second terminal at the repository root and start the client.

```sh
cd frontend
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). Sign-in requires the Google credentials above.

| Directory | Command | Purpose |
| --- | --- | --- |
| `backend/` | `npm start` | Start the API without the development watcher |
| `frontend/` | `npm run lint` | Check the React source with ESLint |
| `frontend/` | `npm run build` | Build the client in `frontend/dist/` |

## License

ISC License.
