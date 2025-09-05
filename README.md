# Movie Recommendation System Backend

This is the backend for a Movie Recommendation System, built with Node.js and Express. It provides RESTful APIs for user management, movie recommendations, reviews, discussions, custom lists, notifications, and more.

## Features
- **User Authentication & Authorization**: Register, login, and manage users with secure authentication.
- **Movie Recommendations**: Get personalized movie recommendations.
- **Reviews & Ratings**: Users can review and rate movies.
- **Custom Lists**: Create and manage custom movie lists.
- **Discussions**: Participate in movie-related discussions.
- **News & Upcoming Movies**: Stay updated with the latest movie news and upcoming releases.
- **Admin Panel**: Admin routes for managing content and users.
- **Notifications**: Receive notifications for relevant activities.

## Project Structure
```
├── config/           # Configuration files (DB, logger, CORS, etc.)
├── controllers/      # Route controllers for business logic
├── middlewares/      # Express middlewares (auth, error handling, etc.)
├── models/           # Mongoose models for MongoDB collections
├── rest/             # REST client files (e.g., for VS Code REST Client)
├── routes/           # Express route definitions
├── server.js         # Main server entry point
├── package.json      # Project metadata and dependencies
```

## Getting Started

### Prerequisites
- Node.js (v14+ recommended)
- MongoDB (local or cloud instance)

### Installation
1. Clone the repository:
   ```sh
   git clone <repo-url>
   cd Movie-Recommendation-System-backend-master
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Configure environment variables:
   - Edit `config/default.js` and other config files as needed for your MongoDB URI, JWT secret, etc.

### Running the Server
```sh
npm start
```
The server will start on the port specified in your config (default: 3000).

## API Endpoints
- **/api/user**: User registration, login, profile
- **/api/movies**: Movie data and recommendations
- **/api/reviews**: Movie reviews
- **/api/lists**: Custom movie lists
- **/api/discussion**: Movie discussions
- **/api/news**: Movie news
- **/api/upcoming**: Upcoming movies
- **/api/admin**: Admin operations
- **/api/notification**: User notifications
- **/api/search**: Search movies, users, etc.

See the `rest/user.rest` file for example requests.

## Technologies Used
- Node.js
- Express.js
- MongoDB & Mongoose
- JWT for authentication
- REST API

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.
