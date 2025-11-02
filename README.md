# 📝 EJS Blog App

A simple yet powerful full-stack blog application built using **Node.js, Express, MongoDB, JWT Authentication, Tailwind CSS & EJS**. This application demonstrates secure user authentication, dynamic content management, and responsive design principles.

## 🚀 Features

- **User Authentication**
  - Secure Registration & Login with JWT
  - Password Hashing with Bcrypt
  - Protected Routes using Cookies & Tokens
  - User Profile Management

- **Blog Management**
  - Create, Read, Update Posts
  - Rich Text Editor Support
  - User-specific Content Management

- **UI/UX**
  - Responsive Design with Tailwind CSS
  - Dynamic Templates using EJS
  - Clean and Modern Interface
  - User-friendly Navigation

## 🛠 Tech Stack

- **Backend**
  - Node.js & Express.js
  - MongoDB with Mongoose ODM
  - JWT for Authentication
  - Bcrypt for Password Security

- **Frontend**
  - EJS Templating Engine
  - Tailwind CSS
  - JavaScript

- **Security**
  - HTTP-only Cookies
  - Password Hashing
  - Protected API Routes

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ejs-blog-app.git
   cd ejs-blog-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory:
   ```env
   PORT=3000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   ```

## 🚀 Usage

1. Start the server:
   ```bash
   npm start
   ```

2. Access the application:
   - Open your browser and visit: `http://localhost:3000`
   - Register a new account or login with existing credentials

## 💻 API Routes

- **Authentication**
  - POST `/auth/register` - User registration
  - POST `/auth/login` - User login
  - GET `/auth/logout` - User logout

- **Posts**
  - GET `/posts` - Get all posts
  - POST `/posts/create` - Create new post
  - PUT `/posts/:id` - Update post
  - DELETE `/posts/:id` - Delete post

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Express.js Documentation
- MongoDB Documentation
- Tailwind CSS Community
- EJS Documentation
