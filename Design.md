# Design Patterns Used in StorySwap

This document describes the software design patterns applied in the **StorySwap** project.  
Patterns are categorized separately for the **Backend (Flask)** and **Frontend (React)** layers.

---

## Backend (Flask + Firebase + SendGrid)

| Pattern                                    | Location                                                                                                | Description                                                                                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Blueprint Pattern**                      | `backend/routes/books.py`, `backend/routes/email.py`, `backend/routes/debug.py`, registered in `app.py` | Used to separate functionality into independent route modules, preventing a monolithic backend.                               |
| **Service Layer Pattern**                  | `backend/services/email_service.py`                                                                     | Email logic is abstracted into a service function, maintaining clean separation between routing and external services.        |
| **Configuration Object Pattern**           | `backend/config.py`                                                                                     | Stores environment variables and application configuration in a central `Config` class for easy management and secure access. |
| **Singleton-like Firebase Initialization** | `backend/firebase_config.py`                                                                            | Firebase Admin SDK is initialized once and shared across the backend, ensuring a single DB connection source.                 |
| **Facade Pattern**                         | `backend/firebase_config.py`                                                                            | Simplifies Firebase initialization and credential handling, providing a clean interface for other modules.                    |
| **Front Controller Pattern**               | `backend/app.py`                                                                                        | Central entry point for all requests, responsible for routing, initializing middleware, and configuration setup.              |

### Backend Summary

The backend architecture emphasizes:

- Modularity
- Separation of concerns
- Scalable structure for adding new features

---

## Frontend (React + Firebase SDK)

| Pattern                                           | Location                                                                           | Description                                                                                                          |
| ------------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Custom Hook Pattern**                           | `src/hooks/useTheme.js`, `src/hooks/useAutoUpdateLocation.js`                      | Business logic reusable across components is abstracted into hooks, improving code organization and maintainability. |
| **Observer / Publish–Subscribe Pattern**          | Inside `useTheme.js` via `window.dispatchEvent(new CustomEvent("themeChange"...))` | Theme updates broadcast events allowing components to react independently without tight coupling.                    |
| **Singleton Pattern (Module Firebase Instances)** | `src/firebase/firebase.js`                                                         | Firebase Auth, Firestore, and Storage are initialized once and shared across the application.                        |
| **Container–Presentational Component Pattern**    | Pages in `/src/pages` and UI components in `/src/components`                       | Pages handle logic and state, while components handle UI rendering for reusability and cleaner structure.            |
| **Client-Side Front Controller (Routing)**        | `src/App.js` using React Router                                                    | Single routing entry point controlling navigation rules and authentication redirects.                                |

### Frontend Summary

The frontend architecture focuses on:

- Reusability through hooks and UI components
- Organized state management
- Predictable and scalable routing

---

### Conclusion

The StorySwap project integrates modern design patterns across both backend and frontend layers. These patterns promote:

- Cleaner code
- Scalability
- Maintainability
- Separation of concerns

This structure ensures the system remains easy to extend and evolve as new functionality is introduced.

---
