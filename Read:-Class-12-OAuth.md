# OAuth
Standardized workflow for authentication as a service

## 4 Roles
* Client: the application accessing user information our front-end
* Resource Server: API server used to access user information our back-end
* Authentication Server: Handles user credentials OAuth
* Resource Owner: User who wants to access resources user

## Authentication Flow
1. Link to Auth Service
* Client -> Auth
2. Redirect to specified query (Auth Code)
* Auth -> API
3. Use Auth Code with app credentials (CLIENT_ID, CLIENT_SECRET)
* API -> Auth
4. Returns Access Token
* Auth -> API
5. Generate client token
* API -> Client