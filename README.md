# Lukelli E-Commerce Prototype

A working e-commerce website built for **Lukelli**, an owner-operated custom accent wall and woodworking studio in Bethesda, MD. Built by a seven-person team in BMGT 407 (Information Systems Projects) at the University of Maryland's Robert H. Smith School of Business, Fall 2026.

## The problem

Lukelli's owner priced every custom quote by hand (about 30 minutes each), requests often arrived missing details, and sales and customer records were split across a Houzz website, an Amazon storefront, and social media. Our goal was one website that handles both of the studio's business processes and gives the owner one secure place to manage them.

## What the site does

**Custom accent wall quotes**
- Accent Walls page with designs, materials, project photos, and live pricing read from the owner's pricing rules
- Guided three-step quote request with an instant preliminary estimate
- Quote Portal with a status tracker (Pending Review, Additional Information Required, Approved, Accepted, Declined, Paid) and a price breakdown
- Follow-up inquiries, accepting or declining the approved quote, and a 30% deposit paid through PayPal

**Pre-built merchandise**
- Store catalog with live stock levels and a cart that blocks quantities above available stock
- PayPal checkout and order confirmation

**Owner and employee tools**
- Quote Dashboard and Merchandise Orders reports with filters, notifications, Print, and Export CSV
- Quote review: approve, adjust, or request more information
- Product, pricing rule, company info, and review management, plus an analytics dashboard
- Read-only employee role

**Across the site**
- Automated emails for quote requests, approvals, clarification requests, and payment receipts
- "Ask Lukelli" AI chatbot that answers from owner-approved information
- Role-based access (customer, owner, read-only employee) with hashed passwords; card data is handled only by PayPal

## Tech stack

- **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Login, Werkzeug password hashing
- **Database:** SQLite (13 tables)
- **Frontend:** HTML, Jinja templates, Bootstrap 5, custom CSS, a little JavaScript
- **Integrations:** PayPal (sandbox), Gmail via yagmail, Google Gemini (google-genai)
- **Reporting:** pandas and Plotly
- **Tools:** PyCharm, Git and GitHub, PythonAnywhere for hosting

## Running it locally

1. Clone the repository and create a virtual environment.
2. Install the packages: `pip install -r requirements.txt`
3. Copy `config_secrets_example.py` to `config_secrets.py` and fill in your own PayPal sandbox, Gmail app password, Flask secret key, and Gemini API key.
4. Build the database with sample data: `python create_db.py`
5. Start the site: `python app.py`, then open http://127.0.0.1:5000

## Team

Edouard Atanesyan, Nick Chang, Jayant Kari, Daniel Parada, Deven Patel, Vignajith (Jeet) Rajesh, and Jennifer Vo.

Beyond the code, the team gathered requirements with the owner, wrote the Statement of Work with SMART objectives, and designed the system (data flow diagrams, ERD, CRUD matrix) before building it.

## My contributions (Edouard Atanesyan)

- Built and connected to the database the customer Quote Portal, Quote Decision, and Deposit Confirmation pages, including the status tracker, price breakdown, and deposit creation
- Added automated quote emails (request received, quote approved, more information needed)
- Added live pricing on the Accent Walls page, read from the owner's pricing rules
- Added Export CSV to the Quote Dashboard and Merchandise Orders reports
- Fixed the follow-up status logic and the saved preliminary estimate
