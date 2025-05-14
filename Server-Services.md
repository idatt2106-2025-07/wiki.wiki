## 🖥️ Server Services

The backend exposes a variety of RESTful services. Below is a categorized overview of all available endpoints. For more detailed API documentation, open the Swagger docs as explained in backend README

### 📍 User Position
APIs for sharing and retrieving user positions.

- `POST /api/position/share` – Share the user's position.
- `GET /api/position/household` – Get positions of household members.
- `GET /api/position/group` – Get positions of group members.
- `DELETE /api/position/delete` – Stop sharing the user's position.

### 🏠 Household Management
APIs for creating and managing households and join requests.

- `POST /api/households` – Create a new household.
- `GET /api/households` – Get current household details.
- `POST /api/households/join-request` – Request to join a household.
- `GET /api/households/requests` – Get all join requests.
- `PUT /api/households/requests/{requestId}/accept` – Accept a join request.
- `PUT /api/households/requests/{requestId}/decline` – Decline a join request.
- `GET /api/households/readiness` – Get household readiness status.
- `GET /api/households/members` – Get household members.

### 📰 News Articles
Endpoints for retrieving news content.

- `GET /api/news` – Get all news articles.
- `GET /api/news/{id}` – Get news article by ID.

### 🔔 Notifications
Endpoints related to incident notifications.

- `POST /api/notification/incidents` – Get incident notifications.

### 📌 Point of Interest (POI)
Endpoints for managing points of interest.

- `POST /api/point-of-interest` – Add a new point of interest.
- `GET /api/point-of-interest` – Get points of interest by type.
- `PUT /api/point-of-interest/{id}` – Update an existing point of interest.
- `DELETE /api/point-of-interest/{id}` – Delete a point of interest.

### 🚨 Affected Area
APIs for managing disaster or emergency-affected areas.

- `POST /api/affected-area` – Add a new affected area.
- `GET /api/affected-area` – Get all affected areas.
- `PUT /api/affected-area/{id}` – Update an affected area.
- `DELETE /api/affected-area/{id}` – Delete an affected area.

### ✉️ Household Invitation
APIs for sending and managing household invitations.

- `POST /api/household-invitations` – Create a household invitation.
- `POST /api/household-invitations/accept` – Accept a household invitation.
- `GET /api/household-invitations/verify` – Verify a household invitation.

### 📦 Items
Endpoints for managing individual items.

- `POST /api/items` – Add a new item.
- `GET /api/items` – Fetch all items.
- `GET /api/items/{id}` – Fetch an item by ID.
- `PUT /api/items/{id}` – Update an item.
- `DELETE /api/items/{id}` – Delete an item.
- `GET /api/items/sort` – Sort items.
- `GET /api/items/search` – Search items by name.
- `GET /api/items/filter` – Filter items by type.
- `GET /api/items/filter-and-sort` – Filter and sort items.

### 📥 Storage Items
APIs for managing household and group storage.

- `POST /api/storage-items` – Add a new storage item.
- `PUT /api/storage-items/{id}` – Update a storage item.
- `DELETE /api/storage-items/{id}` – Delete a household or group storage item.
- `PUT /api/storage-items/emergency-group/{id}` – Update shared storage item.
- `PATCH /api/storage-items/household/{id}/shared-status` – Change shared status of a household storage item.
- `GET /api/storage-items/household` – Get all household storage items.
- `GET /api/storage-items/household/expiring` – Get expiring storage items.
- `GET /api/storage-items/household/by-item/{itemId}` – Get storage items by item ID.
- `GET /api/storage-items/household/aggregated` – Get aggregated household storage.
- `GET /api/storage-items/household/aggregated/sort` – Sort aggregated storage items.
- `GET /api/storage-items/household/aggregated/search` – Search aggregated storage items.
- `GET /api/storage-items/household/aggregated/filter-by-type` – Filter by type.
- `GET /api/storage-items/household/aggregated/filter-and-sort` – Filter and sort.
- `GET /api/storage-items/emergency-group` – Get emergency group shared storage.
- `GET /api/storage-items/emergency-group/by-item/{itemId}` – Get group storage by item ID.

### 👨‍👩‍👧 Emergency Group
APIs for emergency group collaboration.

- `POST /api/emergency-groups` – Add emergency group.
- `GET /api/emergency-groups` – Get emergency groups.
- `POST /api/emergency-groups/invite/{householdName}` – Invite a household.
- `PATCH /api/emergency-groups/answer-invitation/{groupId}` – Respond to an invitation.
- `GET /api/emergency-groups/invitations` – Get all invitations.

### 🔐 Authentication
User login, registration and identity verification.

- `POST /api/auth/register` – Register a new user.
- `POST /api/auth/login` – Log in a user.
- `POST /api/auth/logout` – Log out.
- `POST /api/auth/reset-password` – Reset password.
- `POST /api/auth/new-password-link` – Send reset link.
- `GET /api/auth/verify-email` – Verify email.
- `GET /api/auth/me` – Get logged-in user info.

### 👤 User
- `GET /api/user/profile` – Get user profile.

### 👥 Non-User Members
For managing household members without user accounts.

- `POST /api/non-user-member/add` – Add a non-user member.
- `POST /api/non-user-member/update` – Update non-user member.
- `DELETE /api/non-user-member/delete` – Delete non-user member.

### 👮 Admin
Endpoints for admin and general information.

- `POST /api/admin/register` – Register a new admin.
- `POST /api/admin/2fa` – Verify 2FA token.

#### General Info Management
- `GET /api/general-info/{theme}` – Get info by theme.
- `GET /api/general-info/all` – Get all general info.
- `POST /api/general-info/admin/add` – Add new general info.
- `PUT /api/general-info/admin/update/{id}` – Update general info.
- `DELETE /api/general-info/admin/delete/{id}` – Delete general info.

### 👑 Super Admin
- `POST /api/super-admin/invite` – Invite an admin.
- `POST /api/super-admin/admins/new-password-link` – Send reset link.
- `GET /api/super-admin/admins` – Get all admins.
- `DELETE /api/super-admin/delete/{adminId}` – Delete admin.

### 🔒 hCaptcha
- `POST /api/hcaptcha/verify` – Verify hCaptcha token.

### 📜 Privacy Policy
Manage privacy policies for registered and unregistered users.

- `GET /api/privacy-policy/unregistered` – Get policy for unregistered users.
- `POST /api/privacy-policy/unregistered` – Update policy.
- `GET /api/privacy-policy/registered` – Get policy for registered users.
- `POST /api/privacy-policy/registered` – Update policy.
