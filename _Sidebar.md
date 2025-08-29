## p2

# App Pages Overview

1. **Home Page (`home.page.ts`)**
   - Landing page, shows featured recipes
   - Navigation links to Recipe List page

2. **Recipe List Page (`recipe-list.page.ts`)**
   - Displays all recipes fetched from external JSON
   - Uses **HttpClient** and **Observables**
   - Click a recipe to view details

3. **Recipe Detail Page (`recipe-detail.page.ts`)**
   - Shows ingredients, instructions, and images for a single recipe
   - Option to mark recipe as favorite
   - Favorites persist using **Ionic Storage**