# StudyHub – Student Learning Platform

A responsive student portal built with HTML, CSS and vanilla JavaScript. No Python, Node.js, or build step required.

## Run locally
1. Extract the ZIP.
2. Open the `StudyHub` folder in VS Code.
3. Open `index.html` in a browser (or use the VS Code Live Server extension).

## Demo
- Create an account using any name, email and password (6+ characters).
- Login with the same details.
- Add assignments, notes and attendance records.
- Data is saved in the browser using localStorage.

## GitHub Pages deployment
1. Create a GitHub repository named `studyhub`.
2. Upload `index.html`, `style.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for GitHub Pages to publish your site. Your URL will look like `https://YOUR-USERNAME.github.io/studyhub/`.

## Important demo limitations
This is a front-end college demonstration, not a production authentication system. Accounts and data stay in the same browser on the same device. Passwords are stored locally and are not secure. For real multi-user deployment, connect a backend/database and secure authentication. Timetable, exam and notice content are sample data; edit the `seed` object in `app.js` for your college.
