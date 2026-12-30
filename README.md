# Secret Agent – 3D Escape Room

## Project Description
Secret Agent – 3D Escape Room is a 3D puzzle-solving game in which players explore a mysterious mansion, find hidden clues, solve puzzles, and complete the mission by escaping the mansion.

## Features
- User Registration and Login
- Password Hashing using bcryptjs
- JWT Authentication
- MongoDB Database Connectivity
- Interactive 3D Environment
- WASD Movement Controls
- Mouse Look Controls
- Object Interaction
- Five Mysteries and Puzzles
- Inventory System
- Puzzle Progress Tracking
- Winning Screen

## Technologies Used

**Frontend:**
- HTML
- CSS
- JavaScript
- Three.js

**Backend:**
- Node.js
- Express.js
- MongoDB
- Mongoose
- bcryptjs
- JSON Web Token (JWT)

## Project Structure

```text
Semester-Project/
│
├── index.html
│
└── backend/
    ├── server.js
    ├── package.json
    └── .env
```

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/nabeelakiran9355/Semester-Project.git
```

### 2. Open Backend Folder

```bash
cd Semester-Project/backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend folder and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 5. Start Backend Server

```bash
node server.js
```

### 6. Run Frontend

Open `index.html` in a browser.

## Game Controls

| Key | Function |
|---|---|
| W | Move Forward |
| S | Move Backward |
| A | Move Left |
| D | Move Right |
| Mouse | Look Around |
| E | Interact with Objects |
| ESC | Pause / Exit |

## Project Objective

The objective is to explore the mansion, discover hidden clues, solve five mysteries, and successfully escape.

## Author
Nabeela Kiran

## Project Type
Semester Project – BSIT
