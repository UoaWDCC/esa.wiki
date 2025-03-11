This page will go through some of the basics of how to collaborate on this project.

## Project Structure

* **`./pages`:** Contains page components (Next.js routing).
* **`./components`:** Holds reusable UI components.
* **`./public`:** Stores static assets like images (accessible via `/`).
* **`./styles`:** Stores global and component/page specific styles.
    * **`./styles/components`:** Component-specific styles (CSS modules or styled-components).
    * **`./styles/pages`:** Page-specific styles (CSS modules or styled-components).
    * **`globals.css`:** Global styles (e.g., font imports, base styles).
* **`./pages/api`:** Contains API routes (Next.js API routes).
* **`./api`:** Contains backend logic and database connections.

## Collaborative Development Workflow

1.  **Git Branching:**
    * **Feature Branches:** Create feature branches for each new feature or bug fix (e.g., `feature/user-signup`, `fix/login-error`).
    * **Branch Naming:** Use clear and descriptive branch names.
    * **Regular Commits:** Commit frequently with meaningful commit messages.
    * **Pull Requests (PRs):** Submit PRs for code reviews before merging into `main`.

2.  **Component & Page Development:**
    * **TypeScript:** Use TypeScript for components and pages (`.tsx` files). Define clear types and interfaces.
    * **Tailwind CSS:** Utilize Tailwind CSS utility classes for styling.
    * **Component Creation:**
        * Create a `.tsx` file (PascalCase) in `./components`.
        * Use component-specific props and interfaces.
    * **Page Creation:**
        * Create a `.tsx` file (PascalCase) in `./pages` for new pages.
    * **Reusable Components:** Design components for reusability across the application.
    * **Tailwind Configuration:** Modify `tailwind.config.js` for custom themes, plugins, and utility classes as needed.

3.  **API Route Development:**
    * Create `.ts` files in `./pages/api` for new API routes.
    * Use TypeScript for API route logic.
    * Backend logic and database connections should be placed in the `./api` folder.
    * Implement proper error handling and validation.

4.  **Code Reviews & Collaboration:**
    * **PR Reviews:** Provide constructive feedback on PRs. Focus on code quality, functionality, TypeScript types, and Tailwind usage.
    * **Communication:** Use the WDCC Discord for questions and updates (don't be afraid to spam us with 10123891023780190 questions, we're all here to learn!).
    * **Pair Programming (Optional):** Consider pair programming for complex features or bug fixes.
    * **Regular Meetings:** Attend scheduled meetings and contribute actively.

5.  **Testing & Debugging:**
    * **Development Mode:** Test components and pages in development mode (Next.js hot reloading).
    * **Debugging:** Use browser developer tools and console logs for debugging.

6.  **Environment Variables & Security:**
    * **`.env.local`:** Use `.env.local` for local development environment variables.
    * **Security:** Avoid committing sensitive information to the repository.
    * **API Keys:** Store API keys and secrets securely.

7.  **Coding Standards:**
    * **Consistent Formatting:** Use a code formatter (e.g., Prettier) to maintain consistent code formatting.
    * **Naming Conventions:** Follow consistent naming conventions for variables, functions, and components.
    * **Documentation:** Add comments and documentation to improve code readability.