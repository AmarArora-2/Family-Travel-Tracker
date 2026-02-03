# Family Travel Tracker

A multi-user travel tracking web application where family members can log and visualize their visited countries on an interactive world map. Each family member has a dedicated color-coded tab and map view, with all data stored in PostgreSQL.

## 🚀 Features

- **Multi-User Support** - Track travels for multiple family members (Jack, Amar Arora, Gbola, Ygritte, Arya, Sansa, Angelina, etc.)
- **Color-Coded Tabs** - Each family member has a unique color for easy identification
- **Individual Maps** - Separate map view for each user showing their visited countries
- **Add Family Members** - Dynamic "Add Family Member" button to register new users
- **Country Tracking** - Add visited countries per user via simple text input
- **Visual Highlighting** - Visited countries are colored on the map according to user's assigned color
- **Country Counter** - Real-time total count of visited countries displayed per user
- **Persistent Storage** - All user data and countries saved in PostgreSQL database

## 🛠️ Tech Stack

- **Backend**: Node.js and Express.js
- **Database**: PostgreSQL with relational schema (users and visited_countries tables)
- **Templating**: EJS for server-side rendering
- **Frontend**: HTML5, CSS3, vanilla JavaScript
- **Middleware**: Body-Parser for form handling

## 🗃️ Database Schema

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  color VARCHAR(20) NOT NULL
);

CREATE TABLE visited_countries (
  id SERIAL PRIMARY KEY,
  country_code VARCHAR(3) NOT NULL,
  user_id INTEGER REFERENCES users(id)
);
