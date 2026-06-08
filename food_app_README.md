# 🍔 Food Ordering App

A full-stack food ordering web application built with **Python Flask** and **HTML/CSS/JavaScript**. Users can browse menus, add items to a cart, place orders, track order status, and pay securely — all from a clean, responsive interface.

---

![Python](https://img.shields.io/badge/Python-3.7+-blue)
![Flask](https://img.shields.io/badge/Flask-2.x-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Features

- 🔐 **User Authentication** — Register, login, and logout securely with session management
- 🍽️ **Menu Browsing** — Browse food items by category (starters, mains, desserts, drinks)
- 🛒 **Cart Management** — Add, remove, and update item quantities before checkout
- 💳 **Payment Integration** — Secure checkout with payment gateway support
- 📦 **Order Tracking** — Track your order status from placed to delivered in real time
- 📱 **Responsive Design** — Works seamlessly on mobile, tablet, and desktop

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, JavaScript |
| Database | SQLite / MySQL |
| Authentication | Flask-Login, Flask-Session |
| Payment | Stripe / Razorpay |
| Templating | Jinja2 |

---

## Project Structure

```
food-ordering-app/
│
├── app.py                  # Main Flask application entry point
├── config.py               # App configuration (DB, secret keys)
├── requirements.txt        # Python dependencies
├── .gitignore              # Files excluded from Git
├── LICENSE                 # MIT License
├── README.md               # Project documentation
│
├── templates/              # Jinja2 HTML templates
│   ├── base.html
│   ├── index.html
│   ├── menu.html
│   ├── cart.html
│   ├── checkout.html
│   ├── order_tracking.html
│   ├── login.html
│   └── register.html
│
├── static/                 # Static assets
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── images/
│       └── food/
│
├── models/                 # Database models
│   ├── user.py
│   ├── order.py
│   └── menu.py
│
└── routes/                 # Flask route blueprints
    ├── auth.py
    ├── menu.py
    ├── cart.py
    ├── order.py
    └── payment.py
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/food-ordering-app.git
cd food-ordering-app
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```
FLASK_APP=app.py
FLASK_ENV=development
SECRET_KEY=your_secret_key_here
DATABASE_URL=sqlite:///food_app.db
STRIPE_SECRET_KEY=your_stripe_key_here
STRIPE_PUBLIC_KEY=your_stripe_public_key_here
```

### 5. Initialize the Database

```bash
flask db init
flask db migrate
flask db upgrade
```

### 6. Run the Application

```bash
flask run
```

Visit `http://127.0.0.1:5000` in your browser.

---

## User Flow

```
Register / Login
      ↓
Browse Menu by Category
      ↓
Add Items to Cart
      ↓
Review Cart & Checkout
      ↓
Payment (Stripe / Razorpay)
      ↓
Order Confirmation
      ↓
Track Order Status (Placed → Preparing → Out for Delivery → Delivered)
```

---

## Order Status Flow

| Status | Description |
|--------|-------------|
| ✅ Placed | Order received successfully |
| 🍳 Preparing | Kitchen is preparing your order |
| 🚴 Out for Delivery | Order is on its way |
| 📬 Delivered | Order delivered to customer |

---

## Screenshots

> Add screenshots of your app here.

```markdown
![Home Page](assets/home.png)
![Menu Page](assets/menu.png)
![Cart Page](assets/cart.png)
![Order Tracking](assets/tracking.png)
```

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- [Flask](https://flask.palletsprojects.com/) — Lightweight Python web framework
- [Stripe](https://stripe.com/) — Payment processing
- [Flask-Login](https://flask-login.readthedocs.io/) — User session management
- [Jinja2](https://jinja.palletsprojects.com/) — HTML templating engine
