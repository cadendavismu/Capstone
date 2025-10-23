# Check‑In Admission Proof of Concept (v2)

This repository contains a small proof‑of‑concept application for a
multi‑step mental health check‑in workflow.  It demonstrates how to
look up a client by first name, last name and date of birth, populate
an admission form with existing data, and save updates back to the
database.  This version includes several improvements over the
original prototype:

- ✅ A **step‑by‑step wizard** (language → lookup → form → done) with
  better visual spacing and high‑contrast buttons.
- ✅ Improved form validation using `react‑hook‑form` and a custom
  validator, plus inline helper messages instead of browser alerts.
- ✅ Automatic text‑to‑speech (TTS) buttons next to each label.
- ✅ A thank‑you screen with a confirmation identifier once the
  submission is saved.
- ✅ A robust Python/Flask back‑end with `Flask‑CORS` enabled and
  explicit database commits.  It uses SQLite by default but can
  connect to PostgreSQL or another SQL database by setting a
  `DATABASE_URL` environment variable.

## Running locally

### Prerequisites

- **Node.js** (v18 or newer) and **npm** installed on your machine.
- **Python 3.9+** installed with `pip` available.
- (Optional) **PostgreSQL** if you want to persist data in a more
  durable store.  Otherwise the back‑end will write to a local file
  called `admission.db`.

### Start the back‑end

1. Open a terminal and navigate to the `server` directory:

   ```bash
   cd checkin-admission-poc-v2/server
   ```

2. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. (Optional) Set the `DATABASE_URL` environment variable if you
   would like to use PostgreSQL.  The value should be a SQLAlchemy
   connection string, e.g.

   ```bash
   export DATABASE_URL=postgresql://user:pass@host:5432/dbname
   ```

4. Start the server:

   ```bash
   python app.py
   ```

   The server listens on port 5000 and will log database operations
   to the console.  Leave this window open while using the client.

### Start the front‑end

1. In a new terminal, navigate to the `client` directory:

   ```bash
   cd checkin-admission-poc-v2/client
   ```

2. Install the npm dependencies:

   ```bash
   npm install
   ```

3. Run the React development server, setting `REACT_APP_API_URL`
   so the client knows where to send API requests:

   ```bash
   # On Windows (cmd)
   set "REACT_APP_API_URL=http://localhost:5000" && npm start

   # On macOS/Linux (bash)
   REACT_APP_API_URL=http://localhost:5000 npm start
   ```

   The app will open at `http://localhost:3000`.  You can proceed
   through the wizard, perform lookups and create or update
   admissions.  After submitting, the client shows a success page
   with a confirmation ID.  You can verify your data in `admission.db`
   using a SQLite browser.

### Building for deployment

To deploy this project to a production environment or an Azure App
Service, perform a production build of the client and serve the
static files from the Python server:

```bash
cd checkin-admission-poc-v2/client
npm run build
# copy build output to the server's static directory
cp -r build ../server/public

cd ../server
python app.py  # or use a WSGI server such as Gunicorn
```

You can then zip the `server` folder and upload it via Azure
Deployment Center or your preferred deployment method.

## Project structure

```text
checkin-admission-poc-v2
├── client       # React front‑end
│   ├── package.json
│   ├── public
│   │   └── index.html
│   └── src
│       ├── api.js
│       ├── App.js
│       ├── index.js
│       ├── styles.css
│       └── components
│           ├── AdmissionForm.js
│           ├── LanguageSelect.js
│           ├── Lookup.js
│           ├── Review.js
│           ├── Done.js
│           └── TTS.js
└── server       # Flask back‑end
    ├── app.py
    └── requirements.txt
```
