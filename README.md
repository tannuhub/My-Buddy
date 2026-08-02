# My Buddy

A friendly, beginner-focused campus companion for managing classes, assignments, breaks, and study goals.

## Run locally

1. Install [Node.js 18 or newer](https://nodejs.org/).
2. Open a terminal in this folder.
3. Run `npm start`.
4. Visit `http://localhost:3000`.

No package installation is needed: this project uses only Node's built-in modules.

## What is included

- Responsive landing page with the My Buddy feature overview
- Sign-up, login, logout, and a small student profile
- Passwords hashed with Node's built-in `scrypt` function
- A personalized student dashboard with schedule, deadlines, attendance, and free time
- Weekly timetable view and a visible long-break highlight
- Break Buddy plan with selectable goals
- Persistent quick tasks stored in `data.json` after the first account is created

## Project structure

```
server.js          API, local authentication, and JSON persistence
public/index.html  page structure
public/style.css   responsive visual design
public/app.js      UI behavior and API calls
data.json          created automatically when someone signs up
```

For production, move sessions and user data to a database, add HTTPS, and set the cookie `Secure` flag.
