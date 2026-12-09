🎟️ Conférences — Conference Discovery & Favorites
A responsive Angular application for exploring conferences and events in Tunisia.

Features · Tech Stack · Getting Started · Project Structure · Roadmap
</div>✨ Overview
Conférences is a front-end web application that presents a curated list of conferences and events. Visitors can browse event cards, search by title, category, or location, and keep a personal favorites list during their current session.

The project is built with Angular 21 and uses standalone components, Angular signals, and a lightweight Bootstrap foundation. Its sample event data is currently stored locally in the application; no backend or persistent database is configured.
🚀 Features
- Conference catalogue — browse event cards with descriptions, dates, venues, categories, prices, available places, and likes.
- Live search — filter conferences by title, category, or location.
- Favorites — add conferences to a favorites list and see the selected events in a dedicated panel.
- Duplicate protection — attempting to add an existing favorite displays a warning instead of creating a duplicate.
- Light/dark theme — switch between themes from the navigation bar; the selected theme is saved in browser localStorage.
- Responsive layout — conference cards use a responsive CSS grid and Bootstrap is available for UI utilities.
🧰 Tech Stack
Technology	Role
Angular 21	Application framework and standalone components
TypeScript	Application logic and data models
Bootstrap 5	UI utilities and alert/list styling
RxJS 7	Reactive programming dependency provided by Angular
HTML & CSS	Templates, layout, responsive styling, and theme variables
npm	Dependency and script management


📋 Requirements
Install the following before running the project:
- Node.js — use a version supported by the installed Angular CLI version.
- npm — included with Node.js.
Check your environment:
node --version
npm --version
⚡ Getting Started
1. Clone the repository
git clone <YOUR_REPOSITORY_URL>
cd ACC_DASI13-main
2. Install dependencies
npm install
3. Start the development server
npm start
Open http://localhost:4200/ in your browser. The development server reloads the application when source files change.
4. Create a production build
npm run build
The optimized build is generated in Angular's dist/ output directory.
🧪 Available Scripts
Command	Description
npm start	Starts the Angular development server.
npm run build	Builds the application using the configured production build.
npm run watch	Rebuilds continuously with the development configuration.
npm test	Runs the configured Angular unit-test command.
npm run ng -- <command>	Runs an Angular CLI command through the project script.


🗂️ Project Structure
ACC_DASI13-main/
├── public/
│   ├── Images/                  # Images used by the sample conferences
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── app.config.ts        # Application-level providers
│   │   ├── app.routes.ts        # Route configuration (currently empty)
│   │   ├── app.ts               # Root component and favorites state
│   │   ├── app.html             # Main application layout
│   │   └── core/
│   │       ├── conferencelist/  # Conference catalogue, search, and cards
│   │       ├── footer/          # Footer component
│   │       ├── header/          # Header component
│   │       ├── home/            # Home component
│   │       ├── models/          # Conference data model
│   │       └── navbar/          # Navigation and theme switcher
│   ├── index.html
│   ├── main.ts                  # Angular bootstrap entry point
│   └── styles.css               # Global styles and theme variables
├── angular.json
├── package.json
├── package-lock.json
└── README.md
🧩 How It Works
Conference data
The Conference model (src/app/core/models/conference.ts) describes each event with the following fields:
- id — unique identifier
- titre — conference title
- description — short event description
- date — event date
- lieu — location
- prix — price in Tunisian dinars (DT)
- image — image path relative to the public assets
- nbPlaces — number of available places
- category — event category
- nbLikes — like count
The sample catalogue is currently defined in the Conferencelist component. To add or edit a sample event, update its confList array and ensure its image exists under public/Images/.
Search
The search field filters the catalogue using the conference title, category, and location. Matching is case-insensitive and leading/trailing spaces are ignored.
Favorites
The root App component owns the favorites state using an Angular signal. The conference-list component emits a favoriteAdded event, and the root component updates the favorites list while preventing duplicate entries. Favorites are held in memory and are reset when the application is reloaded.
Theme
The navigation component toggles the document theme between light and dark. Theme colors are defined through CSS custom properties in src/styles.css, and the preference is stored in localStorage.
🧭 Current Scope & Limitations
This repository is currently a front-end prototype. The following are not implemented or configured in the supplied source:
- Backend API or database integration
- User accounts and authentication
- Online booking, registration, or payment
- Server-side event management
- Persistent favorites across devices or browser sessions
- Configured application routes
The header, home, and footer components exist, but their current templates are empty. The application uses sample conference records rather than live event data.
🛣️ Roadmap Ideas
Possible next steps for evolving the prototype:
- Connect the catalogue to a REST or GraphQL API.
- Add event details and registration pages using Angular Router.
- Persist favorites for signed-in users.
- Add category and date filters, sorting, and pagination.
- Build event creation and administration features.
- Add automated tests for search, favorites, and theme behavior.
🤝 Contributing
Contributions and suggestions are welcome:
1. Fork the repository.
2. Create a feature branch: git checkout -b feature/your-feature.
3. Commit your changes: git commit -m "Add your feature".
4. Push the branch: git push origin feature/your-feature.
5. Open a pull request describing your changes.
