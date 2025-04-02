This page will go through some of the basics of how to collaborate on this project.

## Project Structure

```
.
├── public/
│   └── assets # For storing images, icons or other media used in the frontend.
└── src/
    ├── actions # Contains server actions used for interacting with Payload CMS
    ├── app/
    │   ├── (frontend) # The router. Contains pages. 
    │   └── (payload) # Contains Payload specific routes
    ├── collections # Contains Payload CMS collection definitions
    ├── components # Houses global reuseable React components
    ├── styles/
    │   └── global.css # The global CSS file. Contains Tailwind configs as well
    ├── types # Contains TypeScript types and interfaces.
    ├── payload-types.ts # Auto-generated TypeScript types from defined Payload CMS schema. DO NOT CHANGE THIS FILE
    └── payload.config.ts # The main Payload CMS config file
```

## Collaborative Development Workflow

*  **Git Branching:**
    * **Feature Branches:** Create feature branches for each new feature or bug fix (e.g., `feature/user-signup`, `fix/login-error`).
    * **Branch Naming:** Use clear and descriptive branch names.
    * **Regular Commits:** Commit frequently with meaningful commit messages.
    * **Pull Requests (PRs):** Submit PRs for code reviews before merging into `main`.

*  **Component & Page Development:**
    * **TypeScript:** Use TypeScript for components and pages (`.tsx` files). Define clear types and interfaces.
    * **Tailwind CSS:** Utilize Tailwind CSS utility classes for styling.
    * **Component Creation:**
        * Create a `.tsx` file (PascalCase) in `./components`.
        * Use component-specific props and interfaces.
    * **Page Creation:**
        * Create a `.tsx` file (PascalCase) in `./app/(frontend)` for new pages.
    * **Reusable Components:** Design components for reusability across the application.

*  **Code Reviews & Collaboration:**
    * **PR Reviews:** Provide constructive feedback on PRs. Focus on code quality, functionality, TypeScript types, and Tailwind usage.
    * **Communication:** Use the WDCC Discord for questions and updates (don't be afraid to spam us with a billion questions, we're all here to 
      learn!).
    * **Pair Programming (Optional):** Consider pair programming for complex features or bug fixes.
    * **Regular Meetings:** Attend scheduled meetings and contribute actively.

*  **Environment Variables & Security:**
    * **`.env`:** Use `.env` for local development environment variables.
    * **Security:** DO NOT commit sensitive information to the repository.
    * **API Keys:** Store API keys and secrets securely.

*  **Coding Standards:**
    * **Consistent Formatting:** Use a code formatter (e.g., Prettier) to maintain consistent code formatting.
    * **Naming Conventions:** Follow consistent naming conventions for variables, functions, and components.
    * **Documentation:** Add comments and documentation to improve code readability.