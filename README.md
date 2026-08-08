

# Simple Client CRUD Application

A full-stack web application designed to manage client records with full Create, Read, Update, and Delete (CRUD) functionality. The project features a responsive frontend built with React and a RESTful API powered by Node.js and PostgreSQL.

## Features
- ✅ Create, Read, Update, and Delete client records
- 🔍 Real-time client search by name, email, or job
- 📋 Interactive data table with inline editing
- 🎨 Modern UI using Tailwind CSS & DaisyUI
- 🌐 CORS-enabled backend with environment-based configuration
- ☁️ Vercel-ready backend configuration

## Tech Stack
| Layer | Technologies |
|-------|--------------|
| **Frontend** | React, Vite, Tailwind CSS, DaisyUI, Axios |
| **Backend**  | Node.js, Express, `pg` (PostgreSQL), `cors`, `dotenv` |
| **Database** | PostgreSQL |
| **Deployment** | Vercel (Backend), Static Hosting (Frontend) |

## Prerequisites
- Node.js `v18+` and npm/yarn
- A running PostgreSQL instance
- Basic familiarity with environment variables

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/andreikennethmoreno/-simple-crud.git
   cd -simple-crud
   ```

2. **Install Backend Dependencies**
   ```bash
   cd crud-backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../crud-frontend
   npm install
   ```

## Environment Configuration

The backend requires a `.env` file in the `crud-backend/` directory to connect to PostgreSQL. Create it with the following variables:

```env
PG_USER=your_db_username
PG_HOST=localhost
PG_DATABASE=your_db_name
PG_PASSWORD=your_db_password
PG_PORT=5432
```

## Database Schema
Ensure your PostgreSQL database contains the `clients_tb` table. You can initialize it with:
```sql
CREATE TABLE clients_tb (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  job VARCHAR(255),
  rate NUMERIC(10, 2),
  isactive BOOLEAN DEFAULT false
);
```

## Running the Application

Run the backend and frontend in separate terminal windows:

**Terminal 1 (Backend)**
```bash
cd crud-backend
npm run start
# or for auto-reload during development:
npx nodemon src/index.js
```
*Backend will run on `http://localhost:3000`*

**Terminal 2 (Frontend)**
```bash
cd crud-frontend
npm run dev
```
*Frontend will run on `http://localhost:5173` (default Vite port)*

> 💡 **Note:** The frontend currently hardcodes the API base URL to `http://localhost:3000`. For production or different ports, update the `axios` calls in `src/App.jsx` and `src/components/TableList.jsx`.

## API Endpoints

| Method | Endpoint              | Description                  |
|--------|-----------------------|------------------------------|
| `GET`  | `/api/clients`        | Fetch all clients            |
| `POST` | `/api/clients`        | Create a new client          |
| `GET`  | `/api/clients/search?q=<term>` | Search clients by name, email, or job |
| `PUT`  | `/api/clients/:id`    | Update an existing client    |
| `DELETE`| `/api/clients/:id`   | Delete a client by ID        |

## Deployment
- **Backend:** Configured for Vercel via `vercel.json`. Push to a Vercel-linked Git repository to auto-deploy.
- **Frontend:** Build for production with `npm run build` and host the `dist/` folder on any static hosting provider (Vercel, Netlify, GitHub Pages, etc.).
