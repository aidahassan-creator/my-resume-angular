# My Resume Angular

A personal resume website developed using **Angular** as part of the web development tutorial submission. This project transforms a static resume website into a Single Page Application (SPA) with multiple navigable pages.

## Live Website

[View My Resume Website](https://aidahassan-creator.github.io/my-resume-angular/)

## Project Overview

This website presents my personal profile, educational background, technical skills, academic projects, interests, and contact information in a digital resume format.

The application was developed using Angular and Angular Router to enable navigation between different pages without reloading the entire website.

## Features

- **Home Page** – Displays personal profile, introduction, education, and academic projects.
- **Hobbies Page** – Showcases personal interests and technical skills.
- **Contact Page** – Provides contact information and professional links.
- **Resume Download** – Allows visitors to view or download the resume in PDF format.
- **Page Navigation** – Uses Angular Router to navigate between pages.

## Technologies Used

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Application logic |
| HTML | Website structure |
| CSS | Styling and layout |
| Angular Router | Navigation between pages |
| Git & GitHub | Version control and repository hosting |
| GitHub Pages | Website deployment |

## Project Structure

```text
my-resume-angular/
├── public/
│   ├── images/
│   └── resume/
├── src/
│   └── app/
│       ├── pages/
│       │   ├── home/
│       │   ├── hobbies/
│       │   └── contact/
│       ├── app.html
│       ├── app.routes.ts
│       └── app.ts
├── angular.json
├── package.json
└── README.md
```

## Installation and Setup

1. Clone this repository:

```bash
git clone https://github.com/aidahassan-creator/my-resume-angular.git
```

2. Navigate to the project directory:

```bash
cd my-resume-angular
```

3. Install the dependencies:

```bash
npm install
```

4. Start the development server:

```bash
ng serve
```

5. Open the application in your browser:

```text
http://localhost:4200/
```

## Build and Deployment

The application is deployed using GitHub Pages.

Build the production version:

```bash
ng build --configuration=production --base-href "/my-resume-angular/"
```

Publish the generated build:

```bash
npx angular-cli-ghpages --dir=dist/my-resume-angular/browser
```

## Author

**NOR AIDA MAISARAH BINTI HASSAN**

Bachelor of Arts (Hons.) Linguistics and Information Technology  
Universiti Utara Malaysia (UUM)

- GitHub: [aidahassan-creator](https://github.com/aidahassan-creator)
- LinkedIn: [Aida Maisarah](https://www.linkedin.com/in/aidamaisarah26/)

---

*Developed as part of an Angular web development tutorial submission.*