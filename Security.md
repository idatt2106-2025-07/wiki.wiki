### 🔒 Security Backend

The backend implements several mechanisms to ensure secure handling of data and authentication:

- **Password Hashing**: All passwords are securely hashed using BCrypt before being stored in the database.
- **Brute Force Protection**: After 4 failed login attempts, the user account is temporarily locked for 10 minutes.
- **JWT Authentication**: The application uses JWT (JSON Web Tokens) for both authentication and authorization.
- **Endpoint Protection**:
  - All endpoints require valid JWT tokens by default.
  - A role-based access control system ensures that users cannot access admin-specific endpoints.
- **Ownership Validation**: Users cannot manipulate resources they don't own. For example, deletion of an item requires ownership verification through the JWT-authenticated user context.
- **SQL Injection Prevention**: All database queries are executed using Spring's `JdbcTemplate` with parameterized queries (`?`) to prevent SQL injection.
- **OWASP Dependency Check**: The codebase uses the OWASP Dependency-Check plugin, ensuring no dependencies have known vulnerabilities above CVSS score 7. A security report is generated and published to GitHub Pages.
- **Environment Configuration**: Sensitive information (e.g., API keys) is stored in a `.env` file and not hard-coded into the codebase.
- **Two factor authentication**: Admins must log in with two factor autentication.
- **Password requirements**: Password require at least 8 characters, one uppercase, one lowercase, one number and one special character
- **Logging**: All attempts to access endpoints, as well as the response gets logged in console. Allowing for monitoring of potential suspicious or malicious request.

These combined measures contribute to a secure backend architecture that follows modern security best practices.

### 🔒 Security Frontend

- **Secure storage of JWT Tokens:**
JWT tokens are in ```HttpOnly``` cookies, never in ``local/session - storage```, in order to prevent token theft.

- **Input validation:** All user inputs are validated on the client side before being sent in a request to the backend.

- **Role-Based UI Control** UI elements such as admin menus, buttons, or actions are conditionally rendered based on the user's role (decoded from JWT). This prevents exposure of sensitive functionality to unauthorized users.

- **Environment-Based API Configuration** All API base URLs and secrets (third-party API keys for maps or analytics) are loaded from .env files and never hard-coded, ensuring secrets are not exposed in version control.


