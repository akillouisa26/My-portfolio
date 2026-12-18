# Akil Louisa S - Personal Portfolio

A personal portfolio website designed and built from scratch using **HTML, CSS, and JavaScript**, featuring a warm glassmorphism UI and a built-in browser Admin CMS with automatic GitHub sync.

## Live Website
- **Portfolio:** https://akillouisa26.github.io/My-portfolio/

---

## Features
- **Warm Glassmorphism UI:** Custom responsive layout built with Bootstrap 5, custom CSS (`home.css`, `about.css`, `section.css`), and Tabler Icons.
- **Interactive Visuals:** Animated bubble canvas background, cursor glow effect, smooth scroll reveals, project card tilt effects, and a certificate lightbox viewer.
- **Live Visitor Counter:** Tracks and displays portfolio visits.
- **Dynamic Content (`data.json`):** Loads Skills, Education, Internships, Projects, Achievements, Certifications, and CV/Resume links dynamically.
- **Built-in Admin Panel (`admin.js`, `admin.css`):**
  - Password-protected edit mode directly in the browser.
  - Add, edit, and delete Skills, Education, Internships, Projects, Achievements, and Certifications.
  - Upload and auto-push Resume PDF files and certificate images directly to GitHub via the GitHub REST API.
  - Automatic `data.json` sync to the `main` branch using a saved GitHub Personal Access Token (PAT).

---

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (ES6+), Bootstrap 5.3
- **Icons:** Tabler Icons
- **Data & Sync:** JSON (`data.json`), GitHub Contents REST API, `localStorage`
- **Hosting:** GitHub Pages

---

## Project Structure
```text
My-portfolio/
├── index.html          # Main portfolio page
├── home.css            # Hero and navbar styling
├── about.css           # About, skills, and timeline styling
├── section.css         # Projects, achievements, certificates, and contact styling
├── section.js          # UI animations, lightbox, and visitor counter
├── admin.js            # In-browser Admin CMS & GitHub auto-push logic
├── admin.css           # Admin bar, modals, and controls styling
├── data.json           # Dynamic portfolio content & CV reference
├── Images/             # Certificate and portfolio images
└── Akil_Louisa_S.pdf   # Current resume PDF
```
