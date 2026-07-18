# Spotify Manager

A full-stack web app for managing your Spotify playlists — create, edit, and delete playlists, add or remove tracks, and collaborate on shared playlists with other users, all through a custom React interface backed by the Spotify Web API.

## Features

- **Spotify OAuth 2.0 login** — securely authenticate with your Spotify account
- **Playlist management** — create, edit, and delete playlists directly from the app
- **Track management** — search for and add or remove tracks from any playlist
- **Collaborative playlists** — share a playlist with other users and manage it together in real time

## Demo

| | |
|---|---|
| Spotify OAuth | ![Spotify OAuth](demo/Spotify-OAuth-20.gif) |
| Create / Edit / Delete Playlist | ![Playlist CRUD](demo/CreationEditDelete-Playlist.gif) |
| Adding / Removing Tracks | ![Tracks](demo/AddingRemoving-Tracks.gif) |
| Sharing a Collaborative Playlist | ![Sharing](demo/Sharing-a-collab-playlist.gif) |
| User Collaboration | ![Collaboration](demo/User-collaboration.gif) |

## Tech Stack

**Frontend**
- React, React Router, Redux + Redux Thunk, Redux Form
- Semantic UI React, styled-components
- Spotify Web API JS wrapper

**Backend**
- Node.js, Express
- MongoDB with Mongoose
- Spotify Web API (OAuth 2.0 authorization code flow)

## Prerequisites

- [Node.js](https://nodejs.org/) (project was originally built against Node 12; modern LTS versions generally work too)
- A [MongoDB](https://www.mongodb.com/) database — local instance or a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster
- A [Spotify Developer](https://developer.spotify.com/dashboard) account with an app registered
  - Add `http://127.0.0.1:5000/auth/callback` as a Redirect URI in your Spotify app settings

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Backend

```bash
cd SpotifyManagerBackend
cp .env.example .env
```

Fill in `SpotifyManagerBackend/.env`:

```
CLIENT_ID=your_spotify_client_id
CLIENT_SECRET=your_spotify_client_secret
REDIRECT_URI=http://127.0.0.1:5000/auth/callback
MONGO_URI=your_mongodb_connection_string
```

```bash
npm install
npm start
```

The API runs on `http://localhost:5000`.

### 3. Frontend

From the project root:

```bash
cp .env.example .env
```

Fill in `.env`:

```
SPOTIFY_CLIENT_ID=your_spotify_client_id
REACT_APP_REDIRECT_URI=http://127.0.0.1:5000/auth/callback
REACT_APP_BACKEND_URI=http://127.0.0.1:5000
```

```bash
npm install
npm start
```

The app opens at `http://localhost:3000`.

### 4. Log in

Click the login button, authorize with Spotify, and you'll be redirected back into the app with access to your playlists.

## Notes

- `.env` files are gitignored — never commit real credentials. Use `.env.example` as a template.
- If `npm install` fails on a modern Node version due to peer-dependency conflicts, try `npm install --legacy-peer-deps`.

## License

Add a license of your choice (e.g. MIT) if you plan to make this repository public.
