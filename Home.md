Welcome to the Repeat25 wiki!

 App Structure Overview

Here are the main parts of the app that are relevant for the 

project:


 **`src/app/pages/`**  
  Contains the main pages of the Recipes app:
  - `home.page.ts` – landing page, shows featured recipes  
  - `recipe-list.page.ts` – lists all recipes from external JSON  
  - `recipe-detail.page.ts` – shows full recipe details and ingredients  

  src/app/services/`**  
  Holds Angular services, including:
  - Recipe service for fetching JSON data via HttpClient  
  - Storage service for saving favorites using Ionic Storage  

-`src/app/models/`**  
  Contains TypeScript interfaces for recipe data (e.g., `Recipe.ts`)  

- `src/assets/data/`**  
  Stores JSON files or static data used in the app  

- `src/assets/images/`**  
  Contains images for recipes or UI elements  

- src/assets/styles/`**  
  Holds global styles and theming (`styles.scss`)  


-Other important files: 
  - `index.html` – main HTML entry point  
  - `main.ts` – bootstraps the Angular app  
  - `app.module.ts` – main module, imports pages, services, and plugins
