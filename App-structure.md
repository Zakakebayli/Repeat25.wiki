# App Structure Overview

Main parts of the app:

- **`src/app/pages/`** – Contains the pages mentioned above
- **`src/app/services/`** – Angular services:
  - RecipeService: fetches recipes from JSON
  - StorageService: saves favorite recipes
- **`src/app/models/`** – TypeScript interfaces (e.g., Recipe.ts)
- **`src/assets/data/`** – JSON or static data
- **`src/assets/images/`** – Recipe images and icons
- **`src/assets/styles/`** – Global styles and theming (`styles.scss`)
- **`src/environments/`** – Environment configs
- **Other key files**:
  - `index.html` – main HTML file
  - `main.ts` – bootstraps Angular app
  - `app.module.ts` – main Angular module, imports pages/services
