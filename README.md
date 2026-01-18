# Expense Tracker - Full Stack Web Application

A modern, responsive expense tracking application built with React.js, Node.js, Express, and MySQL. Track your daily expenses, visualize spending patterns, and manage your budget efficiently.

## 🚀 Live Demo

- **Frontend URL**: [https://your-expense-tracker.netlify.app](https://your-expense-tracker.netlify.app)
- **Backend API**: [https://your-expense-tracker-api.onrender.com](https://your-expense-tracker-api.onrender.com)
- **GitHub Repository**: [https://github.com/yourusername/expense-tracker](https://github.com/yourusername/expense-tracker)

## 📸 Screenshots

### Dashboard
![Dashboard](https://via.placeholder.com/800x400/667eea/ffffff?text=Dashboard+with+Charts+and+Stats)

### Expense Management
![Expenses](https://via.placeholder.com/800x400/764ba2/ffffff?text=Expense+List+with+Filters)

### Add Expense
![Add Expense](https://via.placeholder.com/800x400/4ECDC4/ffffff?text=Add+New+Expense+Form)

## 🛠️ Tech Stack

### Frontend
- **React.js** - Functional components with hooks
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls
- **Recharts** - Data visualization charts
- **Lucide React** - Modern icon library
- **CSS3** - Responsive design with animations

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MySQL** - Relational database
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Express Validator** - Input validation
- **Helmet** - Security headers
- **CORS** - Cross-origin resource sharing

### Deployment
- **Frontend**: Netlify (or Vercel)
- **Backend**: Render (or Railway)
- **Database**: Railway MySQL (or PlanetScale)

## 📁 Project Structure

```
expense-tracker/
│
├── client/                 # React Frontend
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   └── Navbar.js
│   │   ├── contexts/
│   │   │   └── AuthContext.js
│   │   ├── pages/
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── Dashboard.js
│   │   │   ├── Expenses.js
│   │   │   ├── AddExpense.js
│   │   │   └── EditExpense.js
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── package.json
│   └── .env.example
│
├── server/                 # Node Backend
│   ├── controllers/        # (Future: route handlers)
│   ├── routes/
│   │   ├── auth.js
│   │   ├── expenses.js
│   │   └── categories.js
│   ├── middleware/
│   │   └── auth.js
│   ├── db/
│   │   └── config.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── database/
│   └── schema.sql          # Database schema
│
└── README.md
```

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Categories Table
```sql
CREATE TABLE categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    color VARCHAR(7) DEFAULT '#000000',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Expenses Table
```sql
CREATE TABLE expenses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    category_id INT NOT NULL,
    date DATE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
);
```

## 🔧 Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MySQL Server
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/expense-tracker.git
cd expense-tracker
```

### 2. Database Setup
```bash
# Create database
mysql -u root -p
CREATE DATABASE expense_tracker;

# Import schema
mysql -u root -p expense_tracker < database/schema.sql
```

### 3. Backend Setup
```bash
cd server
npm install

# Create environment file
cp .env.example .env

# Edit .env with your database credentials
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=expense_tracker
JWT_SECRET=your-super-secret-jwt-key

# Start backend server
npm run dev
```

### 4. Frontend Setup
```bash
cd client
npm install

# Create environment file
cp .env.example .env

# Edit .env if needed
REACT_APP_API_URL=http://localhost:5000

# Start frontend development server
npm start
```

### 5. Access the Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- API Health Check: http://localhost:5000/api/health

## 🔗 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user info

### Expenses
- `GET /api/expenses` - Get user expenses (with pagination & filters)
- `POST /api/expenses` - Create new expense
- `PUT /api/expenses/:id` - Update expense
- `DELETE /api/expenses/:id` - Delete expense
- `GET /api/expenses/stats` - Get expense statistics

### Categories
- `GET /api/categories` - Get all categories

### Example API Responses

#### Login Response
```json
{
  "message": "Login successful",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Expenses List Response
```json
{
  "expenses": [
    {
      "id": 1,
      "title": "Grocery Shopping",
      "amount": 85.50,
      "date": "2024-01-15",
      "category_name": "Food & Dining",
      "category_color": "#FF6B6B"
    }
  ],
  "pagination": {
    "current": 1,
    "total": 1,
    "count": 1,
    "overall": 1
  }
}
```

## 🚀 Deployment Guide

### Backend Deployment (Render)

1. **Prepare for Production**
```bash
# In server directory
npm install --production
```

2. **Create Render Service**
- Go to [render.com](https://render.com)
- Create new Web Service
- Connect your GitHub repository
- Set Build Command: `npm install`
- Set Start Command: `npm start`
- Add Environment Variables:
  - `NODE_ENV=production`
  - `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
  - `JWT_SECRET` (use a strong secret)

### Frontend Deployment (Netlify)

1. **Build for Production**
```bash
# In client directory
npm run build
```

2. **Deploy to Netlify**
- Go to [netlify.com](https://netlify.com)
- Drag and drop the `build` folder
- Or connect GitHub repository for auto-deployment

3. **Environment Variables**
- Add `REACT_APP_API_URL` pointing to your deployed backend

### Database Deployment (Railway)

1. **Create MySQL Database**
- Go to [railway.app](https://railway.app)
- Create new MySQL service
- Get connection details
- Update backend environment variables

## 🔐 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - bcryptjs for secure password storage
- **Input Validation** - Express validator for sanitizing inputs
- **Rate Limiting** - Prevent brute force attacks
- **CORS Configuration** - Cross-origin request security
- **Security Headers** - Helmet.js for additional security
- **SQL Injection Prevention** - Parameterized queries

## 🎯 Features

### User Authentication
- ✅ User registration and login
- ✅ JWT-based authentication
- ✅ Protected routes
- ✅ Password hashing

### Expense Management
- ✅ Add new expenses
- ✅ Edit existing expenses
- ✅ Delete expenses
- ✅ View expense list with pagination
- ✅ Filter by category and date range
- ✅ Search expenses

### Dashboard & Analytics
- ✅ Total expenses overview
- ✅ Monthly expense trends
- ✅ Category-wise expense distribution
- ✅ Interactive charts (Bar & Pie charts)
- ✅ Recent expenses list

### UI/UX Features
- ✅ Responsive design for mobile & desktop
- ✅ Modern, clean interface
- ✅ Loading states and error handling
- ✅ Smooth animations and transitions
- ✅ Intuitive navigation

## 🧪 Testing

### Backend Testing
```bash
cd server
npm test
```

### Frontend Testing
```bash
cd client
npm test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙋‍♂️ Support

If you have any questions or need help with setup, feel free to:
- Open an issue on GitHub
- Email: your.email@example.com
- Check the [FAQ](#faq) section below

## ❓ FAQ

**Q: How do I reset my password?**
A: Currently, password reset is not implemented. You can manually update the password in the database or contact the administrator.

**Q: Can I use PostgreSQL instead of MySQL?**
A: Yes, you can use PostgreSQL. You'll need to modify the database configuration and slightly adjust the SQL syntax.

**Q: How do I add new expense categories?**
A: You can add categories directly in the database by inserting into the `categories` table.

**Q: Is the application mobile-friendly?**
A: Yes, the application is fully responsive and works on all device sizes.

## 🔄 Future Enhancements

- [ ] Password reset functionality
- [ ] Email notifications
- [ ] Export expenses to PDF/CSV
- [ ] Budget planning and alerts
- [ ] Multi-currency support
- [ ] Dark mode theme
- [ ] Mobile app (React Native)
- [ ] Advanced analytics and reporting
- [ ] Recurring expenses
- [ ] Expense sharing between users

---

**Built with ❤️ using React, Node.js, and MySQL**
