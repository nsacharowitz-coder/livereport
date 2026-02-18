# Contract Status Feedback Hub

A web application for collecting contract status updates from pricing analysts.

## Features

- **Admin Dashboard**:
  - Password protected (Access code: `AU2468`)
  - Upload contract data via CSV or Excel
  - Manage multiple upload sessions
  - View and filter contracts
  - Export data
  - Delete sessions

- **Analyst Portal**:
  - Secure, link-based access (no password required)
  - View assigned contracts
  - Submit status updates
  - Mobile-responsive design

## Setup

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Database Setup**:
   Ensure you have a PostgreSQL database provisioned. The application uses Drizzle ORM.
   ```bash
   npm run db:push
   ```

3. **Run the Application**:
   ```bash
   npm run dev
   ```
   The server will start on port 5000.

## Usage

### Admin Login
- Go to the homepage.
- Click "Admin Access".
- Enter the password: `AU2468`.

### Uploading Data
- Click "Import New Session".
- Enter a name for the session (e.g., "March 2024 Contracts").
- Upload a CSV or Excel file with the following columns:
  - Site ID
  - Site Name
  - Company Name
  - Allocated To (This maps to Analyst Name)
  - MPAN Bottom Line
  - MPR
  - Supply Type
  - New Supplier

### Analyst Links
- In the dashboard, select a session.
- Filter by analyst to see their specific contracts.
- You can construct analyst links using the format:
  `https://your-domain.com/?session=[SESSION_ID]&analyst=[ANALYST_NAME]`
  
  *Note: The application dashboard provides a "Copy Link" feature for convenience.*

## Tech Stack
- **Frontend**: React, Vite, Tailwind CSS, Shadcn UI
- **Backend**: Node.js, Express
- **Database**: PostgreSQL, Drizzle ORM
