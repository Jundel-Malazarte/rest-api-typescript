# REST API USING TYPESCRIPT

A comprehensive REST API built with Express.js and TypeScript for managing users and products with advanced search functionality.

## Features

- **User Management** - Create, read, and manage user accounts
- **Product Management** - Manage product inventory
- **Search Functionality** - Search users by name or email with case-insensitive matching
- **Security** - Password hashing with bcryptjs and CORS/Helmet protection
- **Type Safety** - Full TypeScript implementation with strict typing

## Tech Stack

- **Runtime** - Node.js
- **Framework** - Express.js
- **Language** - TypeScript
- **Password Hashing** - bcryptjs
- **Validation** - UUID for unique identifiers
- **Security** - Helmet, CORS
- **Development** - ts-node-dev

## Installation

```bash
npm install
```

## Running the Server

```bash
npm run dev
```

The server will start on `http://localhost:7001`

## API Endpoints

### User Search Endpoints

#### Search Users by Name
```
GET /users/search/name?name=<username>
```

**Example Request:**
```
GET http://localhost:7001/users/search/name?name=jundel
```

**Example Response:**
```json
[
  {
    "id": "d079c483-8b6a-404e-9d22-dfd5c08a934f",
    "username": "jundelMalazarte",
    "email": "jundel@gmail.com",
    "password": "$2a$10$EtQn.Q6l426ZnJeSdXLrCecjZ/hiNsyBOVqE1tWALSOQzQWRr5Hk2"
  },
  {
    "id": "e54174c2-2a49-4e7b-83bf-80eba3623a83",
    "username": "jundel200329",
    "email": "jundelmalazarte348@gmail.com",
    "password": "$2a$10$PE9k.Sl0OxjW5ksS89MDReDzZSW1i9JeSW0SSLZ8Wi1vL29ORaFM."
  }
]
```

#### Search Users by Email
```
GET /users/search/email?email=<email>
```

**Example Request:**
```
GET http://localhost:7001/users/search/email?email=jundelmalazarte348@gmail.com
```

### Other Endpoints

- `GET /users` - Get all users
- `GET /products` - Get all products
- `POST /users` - Create a new user
- `POST /products` - Create a new product
- `PUT /users/:id` - Update a user
- `PUT /products/:id` - Update a product
- `DELETE /users/:id` - Delete a user
- `DELETE /products/:id` - Delete a product

## Project Structure

```
src/
├── app.ts                 # Main application entry point
├── users/
│   ├── user.database.ts   # User database operations
│   ├── user.interface.ts  # User type definitions
│   ├── users.routes.ts    # User routes
│   └── userSearch.ts      # User search routes
├── products/
│   ├── product.database.ts   # Product database operations
│   ├── product.interface.ts  # Product type definitions
│   └── products.routes.ts    # Product routes
└── middleware/            # Custom middleware
```

## Testing

Use Thunder Client or Postman to test the endpoints:

1. Open Thunder Client in VS Code
2. Create a new GET request
3. Enter the endpoint URL (e.g., `http://localhost:7001/users/search/name?name=jundel`)
4. Click Send to view the response

## Error Handling

The API includes comprehensive error handling:
- Returns 404 for not found resources
- Returns 400 for invalid requests
- Returns 500 for server errors
- Proper error messages in response body
