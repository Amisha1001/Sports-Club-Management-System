# Rally Sports Club — Sports Club Management System

A responsive, multi-page sports club management website built with HTML5, CSS3 and vanilla JavaScript. It is an upgraded version of a college project, retaining the original sports-club concept and supplied sports imagery.

## Features

- Responsive home page and navigation
- Sports and coach directory
- Events and weekly training schedule
- Player registration with client-side validation
- Player directory with search and delete actions
- Attendance marking by date
- Browser persistence with `localStorage`
- Accessible form labels, status messages and mobile navigation

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or run a local static server from the project folder (for example, `python -m http.server 8000`).
3. Visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new public GitHub repository (for example, `sports-club-management-system`).
2. Upload the contents of this folder to the repository root. Ensure `index.html` is at the root, not inside another folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

## Project structure

```text
sports-club-management-system/
├── index.html
├── players.html
├── register.html
├── coaches.html
├── sports.html
├── events.html
├── training.html
├── attendance.html
├── style.css
├── script.js
├── assets/
│   ├── football.jpg
│   ├── cricket.jpg
│   ├── basketball.jpg
│   ├── badminton.jpg
│   └── cricket-extra.jpg
└── README.md
```

## Important technical note

This is a **front-end portfolio/demo project**, not a production multi-user system. Player records and attendance are stored in the current browser using `localStorage`; they are not uploaded to a server and will not automatically sync across devices or users. The registration form does not create real accounts or authenticate users. A production deployment would require a secure backend, database, server-side validation, authentication and privacy controls. The supplied coach, event, training and initial player records are sample data and should be replaced with verified club information before real-world use.

## Suggested resume entry

**Sports Club Management System | HTML5, CSS3, JavaScript**  
Developed a responsive multi-page sports club website featuring player registration with form validation, searchable player records, sports and coach directories, event and training schedules, and date-wise attendance management. Implemented browser-based data persistence using JavaScript `localStorage` and deployed the static website using GitHub Pages.

## License / image credits

This repository includes image assets supplied with the original project upload. Confirm that you have permission to publish each image publicly before making the repository public. Add the original image credits or replace any image whose license is unclear. Code may be reused and modified for learning purposes.
