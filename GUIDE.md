# Spotify API Artist Info Guide

This guide explains how to use and extend the Spotify API Artist Info project.

## Overview

`main.py` is a simple Python script that authenticates with Spotify using the Client Credentials flow, searches for an artist, and prints a list of tracks.

## Code walk-through (session by session)

1. Load environment variables:

```python
from dotenv import load_dotenv
load_dotenv()
```

`load_dotenv()` reads `.env` and makes `CLIENT_ID` and `CLIENT_SECRET` available through `os.getenv()`.

2. Read credentials from `.env`:

```python
CLIENT_ID = os.getenv("CLIENT_ID")
CLIENT_SECRET = os.getenv("CLIENT_SECRET")
```

This section assigns the values from the `.env` file to Python variables.

3. Ask the user for the artist name:

```python
name_artist = input("input artist name to search: ")
```

This prompts the user in the terminal and stores the entered artist name in `name_artist`.

4. Get an access token from Spotify:

```python
def get_token():
    auth_string = CLIENT_ID + ":" + CLIENT_SECRET
    auth_bytes = auth_string.encode("utf-8")
    auth_base64 = str(base64.b64encode(auth_bytes), "utf-8")

    url = "https://accounts.spotify.com/api/token"
    headers = {
        "Authorization": "Basic " + auth_base64,
        "Content-Type": "application/x-www-form-urlencoded"
    }
    data = {"grant_type": "client_credentials"}
    result = post(url, headers=headers, data=data)
    json_result = json.loads(result.content)
    token = json_result["access_token"]
    return token
```

This function sends the client credentials to Spotify and returns an access token.

5. Build the authorization header:

```python
def get_auth_header(token):
    return {"Authorization": "Bearer " + token}
```

The returned header is used for all subsequent Spotify Web API requests.

6. Search for the artist:

```python
def search_for_artist(token, artist_name):
    url = "https://api.spotify.com/v1/search"
    headers = get_auth_header(token)
    query = f"?q={artist_name}&type=artist&limit=1"

    query_url = url + query
    result = get(query_url, headers=headers)
    json_result = json.loads(result.content)["artists"]["items"]

    if len(json_result) == 0:
        print("No artist with this name exist...")
        return None

    return json_result[0]
```

This function performs an artist search and returns the first matching artist object.

7. Get tracks for the artist:

```python
def get_song_by_artist(token, artist_name):
    url = f"https://api.spotify.com/v1/search?q=artist:{artist_name}&type=track&limit=10"
    headers = get_auth_header(token)
    result = get(url, headers=headers)
    json_result = result.json()
    return json_result["tracks"]["items"]
```

This function searches for tracks by artist name and returns the first 10 tracks.

8. Run the main flow:

```python
token = get_token()
result = search_for_artist(token, name_artist)
print(result["name"])
songs = get_song_by_artist(token, result["name"])

for idx, song in enumerate(songs):
    print(f"{idx + 1}. {song['name']}")
```

This section executes the script flow: token retrieval, artist search, and printing track results.

9. Output behavior:

- If the artist exists, the script prints the artist name followed by a numbered list of track names.
- If the artist does not exist, the script prints `No artist with this name exist...` and stops.

## Prerequisites

- Spotify Developer account
- Spotify application credentials (`CLIENT_ID` and `CLIENT_SECRET`)
- Python 3.8 or newer
- `requests` and `python-dotenv`

## How it works

1. The script loads environment variables using `dotenv`.
2. It reads `CLIENT_ID` and `CLIENT_SECRET` from `.env`.
3. It requests an access token from Spotify's token endpoint.
4. It searches for the given artist name.
5. It retrieves a list of tracks for that artist.
6. It prints the artist name and tracks to the console.

## Setup

1. Install dependencies:

```bash
pip install requests python-dotenv
```

2. Create a `.env` file in the project root:

```env
CLIENT_ID=your_spotify_client_id
CLIENT_SECRET=your_spotify_client_secret
```

3. Run the script:

```bash
python main.py
```

4. Enter an artist name when prompted.

## Example

```text
input artist name to search: Dua Lipa
```

Expected output:

```text
Dua Lipa
1. Levitating
2. Don't Start Now
3. New Rules
...
```

## Extending the project

- Add error handling for HTTP failures and invalid Spotify credentials.
- Add support for additional Spotify search types (albums, playlists, tracks).
- Add command-line arguments so the user can pass the artist name directly.
- Add a feature to display album name and release date for each track.

## Troubleshooting

- If `CLIENT_ID` or `CLIENT_SECRET` is missing, the script will fail when requesting a token.
- If the Spotify API returns no artist results, the script prints `No artist with this name exist...`.
- Ensure your `.env` file is not checked into version control.

## Notes for GitHub

- Keep `README.md` as the main project overview.
- Use `GUIDE.md` for detailed setup, usage, and extension instructions.
- Update both files when you add new features or change the script behavior.
