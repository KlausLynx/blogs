# 📈 Economic Blog

A full-stack blog for sharing articles on economics, markets, and policy. Readers can browse and search posts. Registered authors can write and publish their own.

## Features

- User registration and login
- Create, view, and manage blog posts
- Optional images and videos on posts
- Search posts and filter by category (e.g. Markets, Policy, Trade)
- Dashboard for authors
- Responsive design for phone and desktop

## Tech Stack

| Part | Tools |
|------|-------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| Database | MongoDB Atlas (Mongoose) |
| Media | Cloudinary |

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Add your environment variables

Create a `.env` file inside `backend/`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
PORT=5000
```

### 4. Start the server

```bash
node server.js
```

You should see `MongoDB connected` in the terminal.

### 5. Open the frontend

Open the frontend `index.html` in your browser (or serve it with XAMPP / Live Server).

## API Endpoints

| Method | Route | What it does |
|--------|-------|--------------|
| POST | `/register` | Create a new account |
| POST | `/login` | Log in |
| POST | `/blogs` | Create a blog post |
| GET | `/blogs` | Get all posts (supports `?search=` and `?category=`) |

## Project Structure

```
├── # Pages, styles, scripts
└── backend/     # Express server, routes, models
```

## Contributing

Pull requests are welcome. For big changes, open an issue first to discuss what you'd like to change.

## License

MIT
