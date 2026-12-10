# Database Schema

PostgreSQL schema for the Chi-Chain lean web MVP.

## Tables

### users
- id (uuid, primary key)
- email (text, unique)
- auth_provider (text)
- role (text: worker, employer, admin)
- created_at (timestamp)

### worker_profiles
- user_id (uuid, foreign key)
- display_name (text)
- bio (text)
- skills (text[])
- location_geo (point)
- hourly_rate_amount (numeric)
- hourly_rate_currency (text)
- ai_generated (boolean)
- verified (boolean)

### services
- id (uuid, primary key)
- worker_id (uuid, foreign key)
- title (text)
- description (text)
- category (text)
- price_amount (numeric)
- price_currency (text)
- duration_minutes (int)
- location_geo (point)

### bookings
- id (uuid, primary key)
- employer_id (uuid, foreign key)
- worker_id (uuid, foreign key)
- service_id (uuid, foreign key)
- status (text)
- scheduled_at (timestamp)
- duration_minutes (int)
- amount (numeric)
- currency (text)
- escrow_pda (text)
- created_at (timestamp)
- updated_at (timestamp)

### payments
- id (uuid, primary key)
- booking_id (uuid, foreign key)
- amount (numeric)
- currency (text)
- tx_signature (text)
- status (text)
- created_at (timestamp)

### messages
- id (uuid, primary key)
- booking_id (uuid, foreign key)
- sender_id (uuid, foreign key)
- content (text)
- created_at (timestamp)
- read_at (timestamp)

### reviews
- id (uuid, primary key)
- booking_id (uuid, foreign key)
- reviewer_id (uuid, foreign key)
- reviewee_id (uuid, foreign key)
- rating (int)
- comment (text)
- created_at (timestamp)

### attestations
- id (uuid, primary key)
- booking_id (uuid, foreign key)
- worker_id (uuid, foreign key)
- schema_version (text)
- booking_hash (text)
- issuer (text)
- timestamp (timestamp)
- signature (text)