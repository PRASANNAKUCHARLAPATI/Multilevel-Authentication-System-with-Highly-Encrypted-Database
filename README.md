# 🔐 Secrets Authentication App

## 📌 Objective

The **Secrets Authentication App** is a Node.js-based web application that implements secure user authentication using **Express, MongoDB, and Passport.js**.

The objective of this project is to build a secure login system where users can:

- Register with a username and password
- Log in securely
- Submit anonymous secrets
- View secrets shared by other authenticated users

This project demonstrates practical implementation of authentication, session management, password hashing, and protected routes.

---

## 🛠️ Tech Stack

- [Node.js](https://nodejs.org/en/docs)
- [Express.js](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/docs/)
- [Mongoose](https://mongoosejs.com/docs/)
- [Passport.js](http://www.passportjs.org/docs/)
- [passport-local-mongoose](https://github.com/saintedlama/passport-local-mongoose)
- [express-session](https://www.npmjs.com/package/express-session)
- [EJS](https://ejs.co/)
- [dotenv](https://www.npmjs.com/package/dotenv)


---

## 🧠 Skills Demonstrated

- 🔐 Authentication using [Passport.js](http://www.passportjs.org/docs/)
- 🔑 Password Hashing & Salting using [passport-local-mongoose](https://github.com/saintedlama/passport-local-mongoose)
- 🗄️ MongoDB Database Integration
- 📦 Mongoose Schema Design
- 🛡️ Session Management using [express-session](https://www.npmjs.com/package/express-session)
- 🚦 Route Protection using Express Middleware
- 🧩 Template Rendering with [EJS](https://ejs.co/)
- ⚙️ Environment Variable Management using [dotenv](https://www.npmjs.com/package/dotenv)

---

## 🧠 Backend & Application Security Skills

<div>

<!-- Authentication -->
<img src="https://img.shields.io/badge/-Passport.js-34A853?&style=for-the-badge&logo=passport&logoColor=white" />
<img src="https://img.shields.io/badge/-Passport_Local_Mongoose-2C3E50?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Session_Management-1E88E5?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Express_Session-000000?&style=for-the-badge&logo=express&logoColor=white" />

<!-- Database -->
<img src="https://img.shields.io/badge/-MongoDB-47A248?&style=for-the-badge&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/-Mongoose-880000?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Schema_Design-6A1B9A?&style=for-the-badge" />

<!-- Backend -->
<img src="https://img.shields.io/badge/-Node.js-339933?&style=for-the-badge&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/-Express.js-000000?&style=for-the-badge&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/-REST_API_Development-0288D1?&style=for-the-badge" />

<!-- Frontend -->
<img src="https://img.shields.io/badge/-EJS-8E44AD?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-HTML5-E34F26?&style=for-the-badge&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/-CSS3-1572B6?&style=for-the-badge&logo=css3&logoColor=white" />
<img src="https://img.shields.io/badge/-Bootstrap-7952B3?&style=for-the-badge&logo=bootstrap&logoColor=white" />

<!-- Security -->
<img src="https://img.shields.io/badge/-Password_Hashing-8B0000?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Salting_Techniques-C62828?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Secure_Authentication_Flow-2E7D32?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Route_Protection-1565C0?&style=for-the-badge" />

<!-- Configuration -->
<img src="https://img.shields.io/badge/-dotenv-EC644B?&style=for-the-badge" />
<img src="https://img.shields.io/badge/-Environment_Variables-455A64?&style=for-the-badge" />

</div>

---

## 🚀 Features

- User Registration
- Secure Password Hashing & Salting
- Login Authentication
- Session-Based Authentication
- Protected Routes
- Submit Secret (Authenticated Users Only)
- View All Submitted Secrets
- Logout Functionality

---

## 📂 Project Structure

```
project-folder/
│
├── public/                 # Static files (CSS, images)
│
├── views/                  # EJS templates
│   ├── home.ejs
│   ├── login.ejs
│   ├── register.ejs
│   ├── secrets.ejs
│   └── submit.ejs
│
├── .env
├── app.js
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Step 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/secrets-auth-app.git
cd secrets-auth-app
```

### Step 2️⃣ Install Dependencies

```bash
npm install
```

### Step 3️⃣ Start MongoDB

```bash
mongod
```

### Step 4️⃣ Create `.env` File

Create a file named `.env` in the root folder and add:

```env
SECRET=your_session_secret_here
```

### Step 5️⃣ Run the Application

```bash
node app.js
```

### Step 6️⃣ Open in Browser

```
http://localhost:3000
```

---

## 📌 Available Routes

| Route       | Method | Description                     |
|------------|--------|---------------------------------|
| `/`        | GET    | Home page                      |
| `/register`| GET    | Registration page              |
| `/register`| POST   | Register new user              |
| `/login`   | GET    | Login page                     |
| `/login`   | POST   | Authenticate user              |
| `/secrets` | GET    | View secrets (Protected)       |
| `/submit`  | GET    | Submit secret page (Protected) |
| `/submit`  | POST   | Save user secret               |
| `/logout`  | GET    | Logout user                    |

---

## 🔐 Authentication Flow

1️⃣ User registers via `/register`  
2️⃣ Password is automatically hashed and salted using `passport-local-mongoose`  
3️⃣ User logs in via `/login`  
4️⃣ Passport creates a session  
5️⃣ Protected routes verify authentication using:

```javascript
req.isAuthenticated()
```

6️⃣ Authenticated users can submit secrets via `/submit`  
7️⃣ All submitted secrets are displayed on `/secrets`


---

## 🔒 Security Improvements (Future Enhancements)

- Store session secret securely using environment variables
- Implement HTTPS
- Add OAuth authentication (Google, GitHub login)
- Add CSRF protection
- Add rate limiting
- Encrypt sensitive fields
- Add input validation & sanitization
- Implement JWT-based authentication

---

## 📄 License

This project is open-source and available under the MIT License.
