# Online-Book-Store-Website
An Online Book Store Website using Django is a web application that allows users to browse, search, and purchase books online. It features category filtering, a shopping cart, checkout system, admin management, and AI-powered book summaries, providing a modern and user-friendly digital shopping experience.
# 📚 BookChimp — Online Book Store

A full-stack Django web application for browsing and purchasing books online, with AI-powered book summaries using Google Gemini.

---

## 🚀 Quick Setup

### 1. Clone / Extract the project
```bash
cd bookstore_project
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Add your Gemini API Key
Open `bookstore_project/settings.py` and replace:
```python
GEMINI_API_KEY = 'YOUR_GEMINI_API_KEY_HERE'
```
with your actual Google Gemini API key from https://aistudio.google.com/

### 5. Run database migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Seed sample data (books + categories)
```bash
python manage.py seed_data
```

### 7. Create a superuser (admin)
```bash
python manage.py createsuperuser
```

### 8. Run the development server
```bash
python manage.py runserver
```

### 9. Visit the site
- **Homepage:** http://127.0.0.1:8000/
- **Admin Panel:** http://127.0.0.1:8000/admin/

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏠 Home Page | Hero section, bestsellers, new arrivals, audiobooks |
| 📚 Book Listing | Filter by category, section, search, and sort |
| 📖 Book Detail | Full info, ratings, related books |
| 🤖 AI Summary | Google Gemini generates book summaries on-demand |
| 🛒 Cart System | Add, update, remove items via session |
| 💳 Checkout | Multi-step dummy checkout with order confirmation |
| 📧 Newsletter | Email subscription stored in DB |
| 🔧 Admin Panel | Full CRUD for books, categories, subscribers, orders |

---

## 🗂️ Project Structure

```
bookstore_project/
├── manage.py
├── requirements.txt
├── README.md
├── bookstore_project/
│   ├── settings.py          ← Add your GEMINI_API_KEY here
│   ├── urls.py
│   └── wsgi.py
└── bookstore/
    ├── models.py            ← Category, Book, Cart, Order, Subscriber
    ├── views.py             ← All page views + AI summary endpoint
    ├── urls.py              ← URL routing
    ├── admin.py             ← Admin panel config
    ├── context_processors.py
    ├── templates/bookstore/
    │   ├── base.html        ← Navbar, footer, styles
    │   ├── home.html        ← Landing page
    │   ├── book_list.html   ← Browse/search
    │   ├── book_detail.html ← Single book + AI summary
    │   ├── cart.html        ← Shopping cart
    │   ├── checkout.html    ← Checkout form
    │   ├── order_success.html
    │   └── partials/
    │       └── book_card.html
    └── management/commands/
        └── seed_data.py     ← Sample data loader
```

---

## 🤖 AI Summary Feature

On any book detail page, click **"Generate AI Summary"** to get a Gemini-powered summary.

- First call hits the Gemini API
- Summary is **cached** in the database for future visits
- Make sure your API key is set in `settings.py`

Get your free API key: https://aistudio.google.com/

---

## 🛠️ Tech Stack

- **Backend:** Python 3.10+, Django 4.2
- **Frontend:** Bootstrap 5.3, Playfair Display + DM Sans fonts
- **Database:** SQLite (default)
- **AI:** Google Gemini 1.5 Flash API
- **Media:** Pillow for image handling

---

## 📸 Adding Book Covers

1. Go to **Admin Panel → Books → Edit a book**
2. Upload a cover image (any JPG/PNG)
3. Or set a `cover_color` hex code for a styled placeholder

---

## 🔑 Admin Panel Tips

- URL: `/admin/`
- Mark books as **Bestseller**, **New Arrival**, or **Featured** in the admin
- View all newsletter subscribers under **Subscribers**
- Manage orders and update their status under **Orders**
