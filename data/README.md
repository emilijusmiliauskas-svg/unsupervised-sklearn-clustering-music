# Data

## Source

The dataset contains 5,235 songs with audio features retrieved from the [Spotify Web API](https://developer.spotify.com/documentation/web-api/reference/get-audio-features).

## Access

The notebook downloads the CSV automatically from Google Drive at runtime:

```
https://drive.google.com/uc?export=download&id=1P8gH9hbujxX_mb32cQ4xyKxvtOn08UuH
```

No manual download is needed — just run the notebook.

## Schema

| Column | Type | Description |
|---|---|---|
| name | string | Track title |
| artist | string | Artist name |
| danceability | float | 0.0–1.0 |
| energy | float | 0.0–1.0 |
| key | int | 0–11 (pitch class notation) |
| loudness | float | Typically –60 to 0 dB |
| mode | int | 0 = minor, 1 = major |
| speechiness | float | 0.0–1.0 |
| acousticness | float | 0.0–1.0 |
| instrumentalness | float | 0.0–1.0 |
| liveness | float | 0.0–1.0 |
| valence | float | 0.0–1.0 |
| tempo | float | BPM |
| duration_ms | int | Milliseconds |
| time_signature | int | Beats per bar |
| id | string | Spotify track ID |
| html | string | Spotify track URL |
