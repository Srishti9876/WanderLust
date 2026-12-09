# WanderLust – Travel Listing Web Application

WanderLust is a full-stack travel listing web application that allows users to explore travel destinations, create listings, and share their experiences through reviews and ratings.

## Features

- User Registration and Login
- Create, Edit and Delete Travel Listings
- Browse Travel Destinations
- Add and Manage Reviews
- User Authentication and Authorization
- Image Upload and Storage
- Responsive User Interface

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript, EJS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** Passport.js
- **Image Storage:** Cloudinary

## Installation and Setup

1. Clone the repository:

   `git clone https://github.com/Srishti9876/WanderLust.git`

2. Navigate to the project directory:

   `cd WanderLust`

3. Install dependencies:

   `npm install`

4. Create a `.env` file and configure the required environment variables:

   - MONGO_URL
   - SESSION_SECRET
   - CLOUD_NAME
   - CLOUD_API_KEY
   - CLOUD_API_SECRET

5. Start the application:

   `node app.js`

## Project Structure

- `controllers/` – Handles application logic.
- `models/` – Defines database models.
- `routes/` – Manages application routes.
- `views/` – Contains EJS templates.
- `public/` – Stores CSS and JavaScript files.
- `utils/` – Contains utility functions.
- `init/` – Contains initialization scripts.

## Author

**Srishti Gupta**

## Learning and Development

This repository is being used for learning, understanding, and further development of the WanderLust application. Additional improvements and contributions will be documented as they are implemented.
