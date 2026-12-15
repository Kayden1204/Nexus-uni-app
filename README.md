# Nexus-uni-app
Android social networking and messaging app built in Java with OkHttp, a PHP REST API, and a PostgreSQL database.

# Nexus

Nexus is an Android social networking and messaging application built in Java, backed by a REST-style PHP API and a PostgreSQL database. It was developed as a university team project to handle core social graph features, user authentication, and real-time feed/messaging interactions.

## Features

- **User Authentication:** Account registration and login backed by server-side credential verification.
- **Profiles & Media:** User profile management with custom profile image handling.
- **Social Graph:** Send, accept, and manage friend requests between users.
- **Status Feed & Messaging:** Create and view status posts alongside direct user-to-user messaging.
- **Relational Data Model:** Normalized PostgreSQL schema enforcing foreign-key constraints across users, friendships, posts, and messages.

## Tech Stack

- **Mobile Client:** Java, Android SDK, XML Layouts
- **Networking:** OkHttp (asynchronous HTTP requests and JSON payload parsing)
- **Backend API:** PHP
- **Database:** PostgreSQL
- **Tools:** Android Studio, pgAdmin / psql

## Architecture Overview

1. **Client Layer:** The Android app manages UI state in Java/XML and dispatches background network calls using `OkHttp` so the main UI thread stays responsive.
2. **API Layer:** PHP endpoints receive HTTP requests, validate session/user parameters, and execute parameterized SQL queries.
3. **Data Layer:** PostgreSQL stores user accounts, profile metadata, friendship states, status updates, and message records.

Here is a GitHub `README.md` and a LinkedIn project description for **Nexus**, written in a direct, straightforward style based on your stack and architecture.

---

### 1. GitHub `README.md`

```markdown
# Nexus

Nexus is an Android social networking and messaging application built in Java, backed by a REST-style PHP API and a PostgreSQL database. It was developed as a university team project to handle core social graph features, user authentication, and real-time feed/messaging interactions.

## Features

- **User Authentication:** Account registration and login backed by server-side credential verification.
- **Profiles & Media:** User profile management with custom profile image handling.
- **Social Graph:** Send, accept, and manage friend requests between users.
- **Status Feed & Messaging:** Create and view status posts alongside direct user-to-user messaging.
- **Relational Data Model:** Normalized PostgreSQL schema enforcing foreign-key constraints across users, friendships, posts, and messages.

## Tech Stack

- **Mobile Client:** Java, Android SDK, XML Layouts
- **Networking:** OkHttp (asynchronous HTTP requests and JSON payload parsing)
- **Backend API:** PHP
- **Database:** PostgreSQL
- **Tools:** Android Studio, pgAdmin / psql

## Architecture Overview

1. **Client Layer:** The Android app manages UI state in Java/XML and dispatches background network calls using `OkHttp` so the main UI thread stays responsive.
2. **API Layer:** PHP endpoints receive HTTP requests, validate session/user parameters, and execute parameterized SQL queries.
3. **Data Layer:** PostgreSQL stores user accounts, profile metadata, friendship states, status updates, and message records.

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Kayden1204/nexus.git](https://github.com/Kayden1204/nexus.git)

```

2. **Configure the database:**
* Create a PostgreSQL database and run the schema scripts in `/database` (or import the SQL dump) to initialize the tables and relationships.


3. **Deploy the backend:**
* Place the `/api` PHP files on your web server and update the database connection credentials (`host`, `dbname`, `user`, `password`) in the config file.


4. **Build the Android app:**
* Open the project in Android Studio.
* Update the base API endpoint URL in the network configuration class to point to your server.
* Build and run on an emulator or physical Android device.



## Contributors

Built collaboratively as a three-person software development team.

```

---

### 2. LinkedIn Project Description

**Project Name:** Nexus — Android Social & Messaging Application

**Description:**
> Built Nexus, a full-stack Android social networking and messaging application developed in a three-person team for university coursework. 
>
> **What I built & technical highlights:**
> • **Android Client (Java & XML):** Implemented core user flows including authentication, profile image handling, friend request management, status feeds, and direct messaging.
> • **Asynchronous Networking (OkHttp):** Handled non-blocking client-server communication and JSON parsing between the mobile frontend and remote backend.
> • **Backend & Database (PHP & PostgreSQL):** Designed relational tables and wrote PHP API endpoints to manage user relationships, queries, and server-side error handling.
>
> **Stack:** Java, Android SDK, XML, OkHttp, PHP, PostgreSQL




```
