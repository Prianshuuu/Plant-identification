# 🌿 FloraScan - Plant Identification App

FloraScan is a web-based plant identification application that allows users to upload plant images and identify plant species using the PlantNet API. The application analyzes the uploaded image and displays the most likely plant species along with a confidence score.

## 🚀 Features

- Upload plant images
- Identify plant species using AI-powered PlantNet API
- Display plant name and scientific information
- Show confidence score for predictions
- Simple and user-friendly interface
- Fast and accurate plant recognition

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Packages Used
- Axios
- Multer
- Dotenv

### API
- PlantNet API

## ⚙️ Installation

```bash
git clone https://github.com/Sparsh-Thakur/plant-identification.git
cd plant-identification
npm install
```

Create a `.env` file:

```env
PORT=3000
PLANTNET_API_KEY=your_api_key
```

Run the application:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

## 🔄 How It Works

```text
Upload Plant Image
        ↓
Frontend
        ↓
Node.js + Express Server
        ↓
PlantNet API
        ↓
Plant Species Result
        ↓
Display Name & Confidence Score
```

## 🌱 Future Enhancements

- Multiple image upload support
- Plant care suggestions
- Search history
- Dark mode
- Mobile UI improvements
