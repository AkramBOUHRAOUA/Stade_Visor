# Stade Visor

A small web app for booking time at stadiums in Marseille. You can see each stadium, check which hours are free on a weekly calendar, and book a slot. It's written in Python with Flask and SQLite, with Jinja templates and Tailwind for the pages.

There are three kinds of accounts:

- **clients** can book up to 3 hours a week and cancel their own bookings
- **trainers** can book without the weekly limit
- **admins** add and remove stadiums, see every booking, delete bookings and change people's roles

Slots run by the hour from 8:00 to 19:00. Passwords are hashed with Werkzeug, and there's a dark mode toggle. The interface is in French.

## Running it

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python init_db.py          # creates stadevisor.db and its tables
python create_stadiums.py  # adds 3 sample stadiums
python create_admin.py     # creates an admin account (change the email and password in the script first)
python app.py              # http://127.0.0.1:5000
```

Things I'd add next: confirmation emails for bookings, filtering stadiums by area or type, and a better layout on phones.
