# The Bucket List

**The Bucket List** is a Flask web application that lets you create, view, and manage your personal travel bucket list. It combines Flask, WTForms, and Flask-Bootstrap to provide a smooth, interactive experience with travel-inspired animations.

## Features

- **Add Places**: Add new destinations with required fields such as name, Google Maps URL, opening and closing hours.
- **Form Validation**: All fields are validated using WTForms. Google Maps URLs are checked for valid URLs.
- **Travel-Inspired Styling**: Responsive design with animations to create a travel-like feeling.
- **View Your Bucket List**: Display all added destinations in a structured list.
- **Persistent Storage**: All data is stored in `place-data.csv`.

## Templates

The app uses Jinja2 templates:

- `base.html`: Base template with common structure and styling.
- `index.html`: Main landing page.
- `places.html`: Displays the list of added places.
- `add.html`: Form page to add a new place.

## Installation

1. **Clone the repository**:  
```bash
git clone https://github.com/xxPennyxx/the-bucket-list.git
cd the-bucket-list
````

2. **Create a virtual environment** (recommended):

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

3. **Install dependencies**:

```bash
pip install Flask Flask-Bootstrap WTForms Flask-WTF Werkzeug
```

## Usage

1. **Run the app**:

```bash
python main.py
```

2. **Open your browser** and navigate to:

```
http://127.0.0.1:5002/
```

3. **Add a place** using the form at `/add`. All fields are required, and URLs are validated automatically.

4. **View your bucket list** at `/places`.


## Dependencies

The app requires the following Python packages (install the latest versions):

* `Flask`
* `Flask-Bootstrap`
* `WTForms`
* `Flask-WTF`
* `Werkzeug`

Install them using pip:

```bash
pip install Flask Flask-Bootstrap WTForms Flask-WTF Werkzeug
```

## Notes

* Ensure `place-data.csv` exists in the project root before running the app. The app reads from and writes to this file.
* Animations and styling can be customized in the `static/` folder and `base.html`.
* All fields are required when adding a new place, and URLs are validated automatically.

```
