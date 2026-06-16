# Books API

A simple REST API for managing books using Express.js and MongoDB with Mongoose.

## Features

- Create, read, update, and delete books
- MongoDB integration with Mongoose
- Input validation
- Error handling
- 404 responses for non-existent resources

## Installation

1. Install dependencies:
```bash
npm install
```

2. Make sure MongoDB is running on your system

3. Update `.env` file if needed (default: `mongodb://localhost:27017/books-db`)

## Running the Server

Development mode (with auto-reload):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

Server will run on http://localhost:5000

## API Endpoints

### Create a Book
```
POST /api/books/
Content-Type: application/json

{
  "title": "Book Title",
  "author": "Author Name",
  "price": 29.99
}
```

### Get All Books
```
GET /api/books/
```

### Get a Single Book
```
GET /api/books/:id
```

### Update a Book
```
PUT /api/books/:id
Content-Type: application/json

{
  "title": "Updated Title",
  "author": "Updated Author",
  "price": 39.99
}
```

### Delete a Book
```
DELETE /api/books/:id
```

## Response Examples

**Successful Create (201)**
```json
{
  "_id": "60d5ec49c1234567890abcde",
  "title": "Book Title",
  "author": "Author Name",
  "price": 29.99,
  "createdAt": "2024-06-16T10:30:00.000Z",
  "__v": 0
}
```

**Not Found (404)**
```json
{
  "message": "Book not found"
}
```

## Technologies

- Node.js
- Express.js
- MongoDB
- Mongoose
