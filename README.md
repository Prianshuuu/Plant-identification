# 🌿 PlantID

PlantID is a full-stack plant identification and care platform built with **React, Vite, Express, and MongoDB**. Users can upload plant photos, identify plant species, search botanical information, manage a personal garden, and access plant care resources.

## ✨ Features

- Plant photo upload and identification
- Pl@ntNet and Plant.id API support
- Botanical search through the Trefle API
- Confidence scores and common names
- Scientific names, taxonomy, and reference images
- Personal garden and saved plants
- Plant care blog posts
- User registration and login
- Email verification
- Profile management
- Contact form
- Light and dark themes
- Responsive interface

## 🛠️ Tech Stack

### Frontend

- React 18
- React Router
- Vite
- TypeScript
- Tailwind CSS
- Radix UI
- Lucide React
- Recharts

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT authentication
- bcryptjs
- Multer
- Nodemailer
- Helmet
- Express Rate Limit

### External APIs

- Pl@ntNet API
- Plant.id API
- Trefle API

## 📋 Requirements

- Node.js 20 or newer
- npm
- MongoDB
- A plant identification API key
- A Trefle API token for botanical search
- SMTP credentials for email delivery

## ⚙️ Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd Plant-identification-main
npm install
```

Create a `.env` file in the project root:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/plantid
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

## ▶️ Running the Project

Start the frontend and backend together:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/health
```

### Run the Frontend Only

```bash
npm run client
```

### Run the Backend Only

```bash
npm run server
```

## 🌱 Seed the Admin Account

Add `ADMIN_EMAIL` and `ADMIN_PASSWORD` to `.env`, then run:

```bash
npm run seed
```

The seed script:

- Creates the admin user
- Verifies the admin account
- Adds three starter blog posts

## 🏗️ Production Build

Build the frontend and start the production server:

```bash
npm run build
npm start
```

Set this environment variable in production:

```env
NODE_ENV=production
```

Use production values for MongoDB, JWT secrets, API keys, email credentials, and frontend URLs.

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Runs the frontend and backend in development mode |
| `npm run server` | Runs the Express backend with Nodemon |
| `npm run client` | Runs the Vite frontend server |
| `npm run build` | Type-checks the project and builds the frontend |
| `npm start` | Runs the production Express server |
| `npm run seed` | Creates the admin account and starter blog posts |

## 🔌 API Routes

| Route | Purpose |
|---|---|
| `/api/health` | Server health check |
| `/api/auth` | Registration, login, logout, and authentication |
| `/api/users` | User profile operations |
| `/api/plantid` | Plant photo upload and identification |
| `/api/trefle` | Botanical plant search |
| `/api/garden` | User garden and saved plants |
| `/api/posts` | Blog posts |
| `/api/contact` | Contact form submissions |

Uploaded files are available under:

```text
/uploads
```

## 📁 Project Structure

```text
app/
├── about/
├── blog/
├── contact/
├── profile/
├── search/
├── software/
├── verify-email/
├── App.tsx
├── main.tsx
└── page.tsx

components/
├── ui/
└── reusable application components

hooks/
lib/
public/
server/
├── config/
├── middleware/
├── models/
├── routes/
├── utils/
├── app.js
├── index.js
└── seed.js

uploads/
.env
package.json
vite.config.ts
tsconfig.json
```

## 📸 Identification Flow

1. The user uploads a plant photo.
2. The frontend sends the image to `/api/plantid`.
3. The backend forwards the image to the configured provider.
4. The API returns matching species and confidence scores.
5. The frontend displays the plant details and suggestions.

## 🔒 Security

- Passwords are hashed using bcrypt
- JWT and HTTP-only cookies are used for authentication
- API routes have rate limiting
- Helmet adds HTTP security headers
- CORS restricts requests to the configured frontend URL
- Uploaded files are validated and size-limited
- Secrets should remain outside the GitHub repository

## 🌍 Deployment Notes

Before deploying:

- Configure production environment variables
- Use MongoDB Atlas or another managed MongoDB provider
- Add valid PlantNet, Plant.id, and Trefle credentials
- Set `CLIENT_URL` to the deployed frontend domain
- Use a strong random `JWT_SECRET`
- Enable HTTPS
- Configure SMTP credentials
- Use persistent storage for uploaded files

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Verify the project build:

```bash
npm run build
```

5. Open a pull request.

## 📄 License

Add a `LICENSE` file and specify the license before publishing the repository publicly.

## 🙌 Acknowledgements

- Pl@ntNet
- Plant.id
- Trefle
- MongoDB
- React
- Vite
- Express.js
