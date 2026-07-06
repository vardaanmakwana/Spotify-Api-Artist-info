# Spotify API Artist Info

A small Python script that uses the Spotify Web API to search for an artist and print their top tracks.

## Features

- Uses Spotify Client Credentials flow to authenticate
- Searches for an artist by name
- Retrieves and prints a list of matching tracks

## Requirements

- Python 3.8+
- `requests`
- `python-dotenv`

## Setup

1. Clone the repository:

```bash
git clone https://github.com/vardaanmakwana/Spotify-API-Artist-Info.git
cd Spotify-API-Artist-Info
```

2. Create a virtual environment and activate it:

```bash
python -m venv .venv
.venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install requests python-dotenv
```

4. Create a `.env` file in the project root with your Spotify credentials:

```env
CLIENT_ID=your_spotify_client_id
CLIENT_SECRET=your_spotify_client_secret
```

## Usage

Run the script and enter an artist name when prompted:

```bash
python main.py
```

Example:

```text
input artist name to search: Ed Sheeran
```

The script will print the matched artist name and a list of tracks.

## Notes

- This script uses the Spotify Client Credentials flow, which does not support user-specific playlists or saved tracks.
- Make sure your `.env` file is included in `.gitignore` to keep credentials private.
