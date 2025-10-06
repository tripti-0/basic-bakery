### Cake-A-Licious – Full Project (Frontend + Django Backend)

A responsive bakery website with animated violet theme, product catalog, reviews, contact page, and a Django backend ready with database models for products and orders.

### Features
- Consistent header/footer across all pages (Home, Shop, About, Review, Blog, Contact)
- Animated violet aesthetic theme (gradient header/footer, button gradients, subtle floats)
- Mobile menu toggle, hero slider, product grid, gallery, blog cards
- Prices displayed in Indian Rupees (₹)
- Django backend (SQLite) with models and admin
  - Product, Order, OrderItem, Review, ContactMessage

### Project Structure
- Frontend assets live directly under `ty5sem/` (HTML, CSS, JS, images)
- Django project: `bakery/` and app: `web/`
- Database: `ty5sem/db.sqlite3`

### Prerequisites
- Python 3.11+
- Windows PowerShell (commands below use PS syntax)

### Setup (Windows)
1) Create and activate a virtual environment
```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2) Install dependencies
```
pip install -r requirements.txt
```

3) Apply database migrations
```
python manage.py migrate
```

4) (Optional) Create a superuser for admin
```
python manage.py createsuperuser
```

5) Run the server
```
python manage.py runserver
```

Open the site: `http://127.0.0.1:8000/`
- Home: `/`
- About: `/about/`
- Shop: `/shop/`
- Admin: `/admin/` (if you created a superuser)

### Backend Details
- Database: SQLite at `ty5sem/db.sqlite3`
- Models in `web/models.py`:
  - Product(name, description, price_rupees, image_path, is_active)
  - Order(customer_name, customer_email, customer_phone, address, status)
  - OrderItem(order, product, quantity, price_rupees)
  - Review(name, rating, comment)
  - ContactMessage(name, email, subject, message)
- Admin registrations in `web/admin.py` (includes inline `OrderItem` editing on Orders)

### Current Frontend Integration
- Pages are served via Django views that render the existing HTML files directly
- Static assets (CSS/JS/images) are served in development (DEBUG=True) from the project folder
- Prices displayed as ₹ in `index.html` and dynamic shop cards in `shop.html`

### Customization
- Theme colors are set in `style.css` with CSS variables:
```
:root {
    --brown: #6C5CE7;       /* primary: vibrant violet */
    --primary-dark: #4C3FB1;/* deeper violet */
    --bg: #F6F4FF;         /* soft lavender background */
    --text: #231F3B;       /* deep indigo text */
}
```
- Adjust these to change the look instantly (e.g., switch to teal/lavender/mocha)

### Next Steps (optional)
- Seed sample `Product` rows in admin (`/admin/`) or via a management command
- Wire the Shop page to fetch products from the DB (template or JSON API)
- Add checkout flow to create `Order` and `OrderItem` from the cart
- Implement persisted cart and user authentication if needed

### Troubleshooting
- If you see unstyled pages or missing images, hard-refresh (Ctrl+F5)
- If assets 404 during development, ensure `DEBUG=True` in `bakery/settings.py`
- If migrations warn about unapplied changes, run `python manage.py makemigrations` then `python manage.py migrate`

### Scripts (PowerShell quick copy)
```
python -m venv .venv; .\.venv\Scripts\Activate.ps1; \
 pip install -r requirements.txt; \
 python manage.py migrate; \
 python manage.py runserver
```
