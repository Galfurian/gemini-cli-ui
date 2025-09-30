---
applyTo: '**'
---

# Coding Agent Instructions

## JavaScript/React/Node.js Guidelines

### Code Style

- If ESLint and Prettier are configured, follow their rules for formatting (e.g., semicolons, line length). Otherwise, use defaults below.
- Default to keeping lines under 100 characters for readability, unless project config specifies otherwise.
- Prefer `const` over `let`; use `let` only for variables that require reassignment.
- Naming conventions:
  - `camelCase` for variables, functions, and object properties.
  - `PascalCase` for React components, classes, and constructors.
  - `UPPER_SNAKE_CASE` for constants (e.g., `const API_URL = 'https://api.example.com'`).
- Avoid single-letter variable names except for loop counters (e.g., `i`, `j`) or coordinates (e.g., `x`, `y`).
- Prefix boolean variables with `is`, `has`, or `can` (e.g., `isLoading`, `hasPermission`).
- Keep functions and components short, ideally under 100 lines, with a single, well-defined purpose.

### Documentation

- Use JSDoc for all modules, functions, components, and classes to document purpose, parameters, and return values.
- JSDoc structure:
  - First line: Short summary (imperative mood).
  - Blank line.
  - Detailed description (if needed).
  - Blank line.
  - `@param` for parameters with type and description.
  - Blank line.
  - `@returns` for return value with type and description.
  - Blank line.
  - `@throws` or `@example` if applicable.
- Example:

  ```javascript
  /**
   * Fetches user data from the API.
   *
   * Retrieves user details based on the provided ID.
   *
   * @param {string} userId - The unique identifier for the user.
   * @returns {Promise<Object>} A promise resolving to the user object.
   * @throws {Error} If the API request fails.
   */
  async function fetchUser(userId) {
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  }
  ```

### Imports

- Place imports at the top of the file, after module-level JSDoc comments.
- Group imports in this order, separated by blank lines:
  1. React and React-related imports (e.g., `import React from 'react'`).
  2. Third-party libraries (e.g., `import axios from 'axios'`).
  3. Local application imports (e.g., `import { api } from '@/utils/api'`).
- Use ES6 `import` syntax over CommonJS `require`.
- Prefer absolute imports (e.g., via path aliases like `@/utils`) over relative imports (e.g., `../../utils`).

### Functions and Components

- Use arrow functions (`=>`) for concise event handlers and anonymous functions.
- Prefer functional React components with hooks over class components, leveraging `@types/react` for type safety.
- Avoid excessive parameters; use object destructuring for related parameters.
- Example:

  ```typescript
  import { FC } from 'react';

  interface UserProfileProps {
    userId: string;
    fetchData: (id: string) => Promise<void>;
  }

  const UserProfile: FC<UserProfileProps> = ({ userId, fetchData }) => {
    const [user, setUser] = useState(null);
    // ...
    return <div>{user?.name}</div>;
  };
  ```

### Error Handling

- Use `try-catch` for async operations and handle specific errors (e.g., check `error.name` or `error.code`).
- Log errors using a logging library (e.g., Winston) or `console.error` for debugging.
- Avoid silent error suppression; re-throw or handle errors appropriately.
- Example:

  ```javascript
  import logger from 'winston';

  async function fetchUser(userId) {
    try {
      const response = await api.get(`/users/${userId}`);
      return response.data;
    } catch (error) {
      logger.error(`Failed to fetch user ${userId}: ${error.message}`);
      throw new Error('Unable to fetch user data');
    }
  }
  ```

### Type Safety

- Prefer TypeScript for type safety, especially since `@types/react` is available in the project. Use interfaces or types for complex data structures.
- For JavaScript files, use JSDoc as a fallback for type annotations.
- Example (TypeScript):

  ```typescript
  interface User {
    id: string;
    name: string;
  }

  async function fetchUser(userId: string): Promise<User> {
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  }
  ```

- Example (JSDoc for JavaScript):

  ```javascript
  /**
   * @typedef {Object} User
   * @property {string} id - User ID
   * @property {string} name - User name
   */

  /**
   * @param {string} userId - User ID
   * @returns {Promise<User>} User data
   */
  async function fetchUser(userId) {
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  }
  ```

### Testing

- Plan to add Jest or Vitest for unit testing and React Testing Library for component testing when testing tools are integrated into the project.
- Aim for at least 80% test coverage on critical paths.
- Mock external dependencies (e.g., APIs) to isolate tests.
- Example (for future Jest setup):

  ```javascript
  describe('fetchUser', () => {
    it('fetches user data successfully', async () => {
      const user = await fetchUser('123');
      expect(user).toHaveProperty('id', '123');
    });
  });
  ```

### Accessibility (a11y)

- Use semantic HTML and ARIA attributes for accessibility.
- Test with tools like Lighthouse or axe when available.
- Example:

  ```jsx
  <button aria-label="Close dialog">Close</button>
  ```

### Security

- Audit dependencies with `npm audit` or tools like Dependabot.
- Sanitize user inputs to prevent XSS (e.g., use `DOMPurify` for React).
- Avoid exposing sensitive data in logs or error messages.

### Performance

- Optimize React with `useMemo` and `useCallback` to prevent unnecessary re-renders.
- Cache API responses in Node.js where appropriate.
- Example:

  ```typescript
  const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
  ```

## Git Workflow

### Commits

- Use Conventional Commits format: `<type>(scope): short summary`.
- Allowed types: `feature`, `fix`, `documentation`, `style`, `refactor`, `performance`, `test`, `build`, `ci`, `chore`, `revert`, `security`, `ux`.
- Examples:
  - `feat(api): add user endpoint`
  - `fix(ui): correct button alignment`
- Keep commit messages concise and descriptive.

### Branches

- `main`: Stable, production-ready code.
- `develop`: Integration branch for ongoing development.
- `feature/<feature-name>`: For new features, branched from `develop`.

### Release Process

1. **Prepare `develop`**:
   - Merge all features and fixes into `develop`.
   - Update `CHANGELOG.md` using `git log --pretty=format:"- (%h) %s"`.
   - Update version numbers (e.g., in `package.json`).
   - Run tests and ensure stability.
2. **Merge to `main`**:
   - `git checkout main`
   - `git merge --no-ff develop`
   - Tag release: `git tag -a v<version> -m "Release v<version>"`
   - Push changes: `git push origin main --tags`
3. **Sync `develop`**:
   - `git checkout develop`
   - `git merge --no-ff main`
   - Push changes: `git push origin develop`
4. **Optional Automation**:
   - Use `semantic-release` for automated versioning and changelog generation when CI/CD is set up.

### Pull Requests

- Include a clear description linking to relevant issues.
- Ensure CI checks (linting, tests, builds) pass when implemented.
- Require at least one reviewer approval for non-trivial changes.

## Agent-Specific Guidelines

- Generate code that adheres to ESLint/Prettier rules if configured, or follow default style guidelines.
- Include JSDoc or TypeScript annotations for all generated functions and components.
- Suggest unit tests for generated code (e.g., Jest tests for functions) when testing tools are available.
- Ensure accessibility (e.g., ARIA attributes) and performance optimizations (e.g., `useMemo`).
- Example generated code with suggested test:

  ```typescript
  /**
   * Calculates the square of a number.
   *
   * @param {number} num - The number to square.
   * @returns {number} The squared result.
   */
  const square = (num: number): number => num * num;

  // Suggested test (for future Jest setup)
  describe('square', () => {
    it('returns the square of a number', () => {
      expect(square(4)).toBe(16);
    });
  });
  ```

## Additional Notes

- For monorepos, use tools like Nx or Turborepo and adjust import paths.
- For server-side rendering (e.g., Next.js), ensure components are SSR-compatible.
- For internationalization (i18n), use libraries like `react-i18next`.
- Integrate with CI/CD pipelines (e.g., GitHub Actions) for automated testing and releases when implemented.
