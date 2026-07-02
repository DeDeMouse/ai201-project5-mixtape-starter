# Mixtape Codebase Structure

## AI usage

I used an AI coding assistant (Claude Code) throughout this project, mainly to orient myself in an unfamiliar Flask codebase and to pressure-test my reasoning about each bug before fixing it.

**What I asked it to explain, trace, or summarize**

- Explain `models.py`: its purpose, the seven models, the association tables, and what each `to_dict()` does.
- Trace end-to-end how a song reaches a user's feed across `routes/` and `services/`, the write path (`listen` → `record_listening_event` → commit `ListeningEvent`) and the read path (`listening_now` → `get_friends_listening_now`).
- Judge whether specific behaviors were actually bugs before I committed to a fix (the missing `song_rated` notification, the 24-hour "listening now" window, the playlist and search issues).

**What it helped me understand**

- The layered request flow (routes → services → models) and that feeds are *derived* from `ListeningEvent` rows rather than stored.
- Precise root causes: the Sunday `weekday() != 6` streak guard, the `songs[:-1]` slice dropping the last playlist song, and `rate_song()` never notifying the sharer the way `add_to_playlist()` does.

**Where I had to verify myself, or the AI was incomplete / off**

- **Search "duplicate" bug:** the AI could not confirm my premise from reading the code, when we actually ran it, the song appeared only *once* and the test passed. Only after empirical checking did we establish that the `outerjoin(song_tags)` really does fan out to one row per tag, but the duplication is *masked* by SQLAlchemy's legacy-`Query` auto-dedup, a latent bug, not an active one. I had to verify at runtime rather than trust the first explanation.
- **Listening-now threshold:** the reproduction alone didn't uniquely determine the correct window, the AI inferred 30 minutes from `seed_data.py`'s intent. I checked that against the seed's expectations instead of accepting the number blindly.
- **`models.py` walkthrough** flagged missing null-checks on timestamp `to_dict()` calls as a "candidate bug." That was a plausible lead that turned out not to be a real defect, a reminder to treat the AI's suggestions as leads to check, not conclusions.
- After every fix I re-ran the full test suite, and I confirmed via `git stash` that the two pre-existing playlist failures were unrelated before trusting the AI's attribution.

## Architecture overview

Mixtape is a small Flask API organized into three primary layers:

```text
HTTP request
    -> Flask blueprint in routes/
    -> business operation in services/
    -> SQLAlchemy models and association tables in models.py
    -> database
    -> model.to_dict()
    -> JSON response
```

## Main files and directories

### `app.py`

Defines the shared Flask-SQLAlchemy `db` object and the `create_app()` application factory. The factory:

- creates and configures the Flask application,
- defaults to `sqlite:///mixtape.db`, with `DATABASE_URL` and `SECRET_KEY` environment overrides,
- accepts a configuration dictionary, which allows tests to use an in-memory database,
- initializes SQLAlchemy,
- registers the song, playlist, user, and feed blueprints under their URL prefixes, and
- creates all database tables inside an application context.

### `models.py`

Defines seven SQLAlchemy models:

- `User` stores identity fields, listening-streak state, and creation time. Its relationships expose shared songs, ratings, listening events, notifications, playlists, and friends.
- `Tag` stores a unique tag name.
- `Song` stores title, artist, optional album and genre, the sharing user, sharing time, and an optional note. It relates to ratings, listening events, and tags.
- `ListeningEvent` records that one user listened to one song at a particular time. Feed data is derived from these records.
- `Rating` stores a user's 1–5 score for a song. A unique constraint on `(user_id, song_id)` permits only one rating per user/song pair.
- `Playlist` stores its name, creator, creation time, collaboration flag, and related songs.
- `Notification` stores a recipient, type, human-readable body, creation time, and read state.

It also defines three association tables:

- `friendships` is a self-referential user-to-user many-to-many table. The application inserts both directions when it wants a friendship to be bidirectional.
- `song_tags` is the many-to-many join between songs and tags.
- `playlist_entries` is the many-to-many join between playlists and songs. In addition to both foreign keys, it stores explicit `position`, `added_by`, and `added_at` metadata. Playlist ordering therefore comes from `position`, not implicit insertion order.

### `routes/`

Each route module defines a Flask blueprint for one API area.

- `routes/songs.py` exposes song search, song detail, rating, and listen endpoints. It delegates to `search_service`, `notification_service`, and `streak_service`.
- `routes/playlists.py` exposes playlist creation, metadata retrieval, ordered-song retrieval, and song addition. It delegates to `playlist_service` and `notification_service`.
- `routes/users.py` exposes user details, streaks, notifications, and marking notifications read. Most operations delegate to services, although `get_user()` queries the `User` model directly.
- `routes/feed.py` exposes the friends-listening-now and general activity feeds through `feed_service`.
- `routes/__init__.py` is an empty package marker.

The registered endpoint groups are:

| Prefix | Main endpoints | Responsibility |
| --- | --- | --- |
| `/songs` | search, detail, rate, listen | Song discovery and user interactions |
| `/playlists` | create, detail, list songs, add song | Playlist management |
| `/users` | profile, streak, notifications | User state and notification access |
| `/feed` | listening now, activity | Friend listening activity |

### `services/`

The service modules group business operations by feature:

- `streak_service.py`
  - `record_listening_event()` creates a `ListeningEvent`, calls `update_listening_streak()`, and commits both changes.
  - `update_listening_streak()` starts, preserves, increments, or resets a user's streak based on calendar-day differences.
  - `get_streak()` retrieves the stored streak for a user.
- `feed_service.py`
  - `get_friends_listening_now()` finds listening events from the requesting user's friends within `RECENT_THRESHOLD`, orders them newest first, and keeps only the newest event per friend.
  - `get_activity_feed()` returns up to 20 of the friends' most recent listening events without the recency filter or per-friend deduplication.
  - Both functions assemble response objects from `User`, `Song`, and `ListeningEvent` data. There is no persistent `Feed` model.
- `search_service.py`
  - `search_songs()` performs a case-insensitive partial match against song title or artist and serializes matching songs with their tags.
  - `get_song()` retrieves and serializes one song by ID.
- `playlist_service.py`
  - `create_playlist()` validates the creator, creates the playlist, and commits it.
  - `get_playlist_songs()` joins through `playlist_entries` and orders songs by the association table's `position` column.
  - `get_playlist()` returns playlist metadata.
  - `get_user_playlists()` returns playlists created by a particular user, although no current route calls it.
- `notification_service.py`
  - `create_notification()` creates and commits a notification.
  - `add_to_playlist()` validates the song, adding user, and playlist, adds the song if it is absent, and notifies the song's original sharer when someone else adds it.
  - `rate_song()` validates the score, song, and user, then creates or updates the user's `Rating` record.
  - `get_notifications()` retrieves a user's notifications newest first, optionally filtering to unread records.
  - `mark_as_read()` updates and commits a notification's read state.
- `services/__init__.py` is an empty package marker.

### `seed_data.py`

Recreates the database and populates representative development data: users, bidirectional friendship rows, tags, songs, listening events, playlists with positioned entries, and a notification. It deliberately includes songs with different tag counts, old and recent listening activity, and multi-song playlists so the service behavior can be exercised.

### `tests/`

The pytest suite tests service functions directly rather than going through Flask's HTTP test client:

- `test_streaks.py` covers initial, same-day, consecutive-day, skipped-day, and Sunday streak behavior.
- `test_search.py` covers title/artist matching, empty results, and duplicate prevention for songs with zero, one, or multiple tags.
- `test_playlists.py` covers complete and correctly ordered playlist retrieval and empty playlists.

Each test module creates an application configured with an in-memory SQLite database and builds only the fixture data needed by that service.

## Data flow

### Application startup

```text
create_app()
    -> apply default and supplied configuration
    -> db.init_app(app)
    -> import and register four blueprints
    -> db.create_all()
    -> return Flask application
```

### User searches for a song

```text
GET /songs/search?q=<query>
    -> routes.songs.search()
    -> services.search_service.search_songs(query)
    -> query Song with a case-insensitive title/artist filter
    -> Song.to_dict() for each result, including tag names
    -> JSON {"results": [...], "count": n}
```

### User listens to a song and the event appears in friends' feeds

```text
POST /songs/<song_id>/listen
    -> routes.songs.listen()
    -> services.streak_service.record_listening_event(user_id, song_id)
    -> create ListeningEvent
    -> update_listening_streak(user, now)
    -> commit
```

The event is not copied into separate feed records. When a friend later requests a feed, it is calculated from listening events:
```text
GET /feed/<friend_id>/listening-now
    -> routes.feed.listening_now()
    -> services.feed_service.get_friends_listening_now(friend_id)
    -> load requesting user and their friend IDs
    -> query recent ListeningEvent rows for those IDs
    -> keep the newest event per friend
    -> load and serialize each friend and song
    -> JSON feed
```

### User rates a song

```text
POST /songs/<song_id>/rate
    -> routes.songs.rate()
    -> services.notification_service.rate_song(user_id, song_id, score)
    -> validate score, song, and user
    -> find existing Rating for the user/song pair
    -> update it or create a new Rating
    -> commit
    -> Rating.to_dict()
    -> JSON response
```

### User adds a song to a playlist

```text
POST /playlists/<playlist_id>/songs
    -> routes.playlists.add_song()
    -> services.notification_service.add_to_playlist(playlist_id, song_id, added_by)
    -> validate Song, User, and Playlist
    -> append and commit the song if it is not already present
    -> if the adder is not the original sharer:
         create_notification(..., "song_added_to_playlist", ...)
         -> commit notification
    -> JSON success response
```

Reading a playlist takes a separate path: `GET /playlists/<playlist_id>/songs` calls `playlist_service.get_playlist_songs()`, which joins `Song` to `playlist_entries`, filters by playlist, orders by `position`, and serializes the songs.

### User reads notifications

```text
GET /users/<user_id>/notifications?unread_only=true|false
    -> routes.users.notifications()
    -> notification_service.get_notifications(user_id, unread_only)
    -> filter Notification by recipient and optional read state
    -> order newest first
    -> Notification.to_dict()
    -> JSON response

POST /users/notifications/<notification_id>/read
    -> routes.users.read_notification()
    -> notification_service.mark_as_read(notification_id)
    -> set read = True
    -> commit
```

## Bug Reproduction

### 1. Listening streak resets instead of incrementing on Sunday

I reproduced the boundary condition in `services/streak_service.py` with the following user state and timestamps:

- Initial `listening_streak`: `1`
- `last_listened_at`: Saturday, June 15, 2024 at 12:00 UTC
- Next listen time (`now`): Sunday, June 16, 2024 at 12:00 UTC

The reproduction sequence was:

1. Start with a user whose streak is `1` and whose last listen was Saturday.
2. Pass the user and the Sunday timestamp to `update_listening_streak()`.
3. The function calculates `days_since_last == 1`, so the listens are on consecutive calendar days.
4. Python returns `6` for `today.weekday()` on Sunday.
5. The condition `days_since_last == 1 and today.weekday() != 6` therefore evaluates to `False`.
6. Execution enters the `else` branch and assigns `user.listening_streak = 1` instead of incrementing it to `2`.

I evaluated the relevant date and branch values directly and observed:

```text
last=2024-06-15T12:00:00+00:00 weekday=5
now=2024-06-16T12:00:00+00:00 weekday=6
days_since_last=1
condition=False
initial_streak=1 resulting_streak=1 expected_streak=2
```

I ran that specific test using `pytest -q tests/test_streaks.py::test_streak_increments_on_sunday`, which confirms this error.

### 2. Friends Listening Now includes a friend who listened yesterday

I reproduced the overly broad feed window with an in-memory SQLite database and the real `GET /feed/<user_id>/listening-now` endpoint. The test data was:

- Feed owner: `viewer-id`
- Friend inside the configured threshold: `yesterday_friend`
- That friend's listening event: June 30, 2026 at 21:43:49 UTC, 23 hours before the request
- Control friend: `old_friend`
- The control friend's listening event: June 30, 2026 at 19:43:49 UTC, 25 hours before the request
- Request time: July 1, 2026 at 20:43:49 UTC

Both events occurred on the previous UTC calendar date. The reproduction sequence was:

1. Create the feed owner and two friends, then associate both friends with the feed owner through `friendships`.

2. Create a song and `ListeningEvent` for `yesterday_friend` with `listened_at = now - 23 hours`.

3. Create a control song and event for `old_friend` with `listened_at = now - 25 hours`.

4. Send `GET /feed/viewer-id/listening-now`.

5. `get_friends_listening_now()` calculates its cutoff as `now - RECENT_THRESHOLD`, where `RECENT_THRESHOLD` is 24 hours.

6. The query includes the 23-hour-old event because it satisfies `listened_at >= cutoff`, even though the event occurred yesterday. The 25-hour-old control event is excluded.

The observed result was:

```text
now_utc=2026-07-01T20:43:49.593034+00:00
event_23h=2026-06-30T21:43:49.593034 is_previous_date=True
event_25h=2026-06-30T19:43:49.593034 is_previous_date=True
status=200 count=1
returned=['yesterday_friend']
expected_listening_now=[]
```

This confirms that the endpoint implements "within the last 24 hours," not "listening now." An event from the previous day remains visible until it becomes more than 24 hours old, which is why `yesterday_friend` appears in the feed.

### 3. Song search outer join produces one row per tag

I tested the duplicate-search condition with an in-memory SQLite database and a song that had three tags. The test data was:

- Song ID: `song-id`
- Title: `Crown Heights Anthem`
- Artist: `Borough Kings`
- Search query: `Crown Heights`
- Associated tags: `rap`, `hip-hop`, and `boom bap`

The reproduction sequence was:

1. Create the song and three `Tag` records.
2. Insert three `song_tags` rows, one for each tag associated with the same song.
3. Run the `outerjoin` from `search_songs()` while selecting the song ID and title, so the underlying joined rows are visible.
4. Call `search_songs("Crown Heights")` through the service.
5. Send `GET /songs/search?q=Crown%20Heights` through the HTTP endpoint.
6. Compare the joined row count with the serialized service and endpoint counts.

The join-level duplication was reproduced:

```text
tag_count=3
tags=['rap', 'hip-hop', 'boom bap']
joined_row_count=3
joined_rows=[
  ('song-id', 'Crown Heights Anthem'),
  ('song-id', 'Crown Heights Anthem'),
  ('song-id', 'Crown Heights Anthem')
]
```

Each `song_tags` match produces a separate SQL result row for the same song. A song with two tags would similarly produce two rows, which is the source of the reported duplicate-search behavior when those rows are serialized independently.

In the currently installed SQLAlchemy 2.0.51 environment, the legacy `db.session.query(Song).all()` call automatically deduplicates full ORM entities by primary key. Consequently, the duplicate rows are masked before `search_songs()` serializes them:

```text
service_count=1 service_titles=['Crown Heights Anthem']
http_status=200 http_count=1 http_titles=['Crown Heights Anthem']
```

### 4. Rating a friend's shared song does not notify the original sharer

I reproduced the missing `song_rated` notification with an in-memory SQLite database and the real Flask routes and service code. The test data was:

- Original sharer: user ID `sharer-id`
- Rater: user ID `rater-id`
- Friendship: both `sharer-id -> rater-id` and `rater-id -> sharer-id` existed in `friendships`
- Song: ID `song-id`, title `Shared Track`, with `shared_by="sharer-id"`
- Rating input: `user_id="rater-id"` and `score=5`
- Notifications for the sharer before rating: `0`

The reproduction sequence was:

1. Create the sharer and rater as two different users and add the bidirectional friendship rows.
2. Create `Shared Track` with `shared_by` set to the sharer's ID.
3. Send `POST /songs/song-id/rate` with JSON `{"user_id": "rater-id", "score": 5}`.
4. The route calls `notification_service.rate_song()`, which validates the input, creates the `Rating`, and commits it.
5. Request the sharer's notifications with `GET /users/sharer-id/notifications`.
6. Compare the persisted result with the expected behavior: the rating exists, but there is no notification whose type is `song_rated` for the original sharer.

The observed HTTP results were:

```text
POST /songs/song-id/rate
status: 201
body: {"score": 5, "song_id": "song-id", "user_id": "rater-id", ...}

GET /users/sharer-id/notifications
status: 200
body: {"count": 0, "notifications": []}
```

A direct database check produced the same result:

```text
rating_saved=1 saved_score=5
song_rated_notifications_for_sharer=0 expected=1
```

The trigger condition is specifically that a user other than the original sharer rates the shared song. `add_to_playlist()` handles the equivalent case by checking `song.shared_by != added_by_user_id` and calling `create_notification()`. `rate_song()` ends immediately after committing and returning the rating, so it never creates the corresponding `song_rated` notification.

### 5. Playlist retrieval silently drops the final song

I reproduced the missing final song with an in-memory SQLite database, the real `get_playlist_songs()` service, and the playlist HTTP endpoint. The test data was:

- Playlist ID: `playlist-id`
- Playlist name: `Five Tracks`
- Five songs titled `Track 1` through `Track 5`
- Five `playlist_entries` rows with positions `1` through `5`, matching the track numbers

The reproduction sequence was:

1. Create a user and the `Five Tracks` playlist.
2. Create five songs and insert all five into `playlist_entries` with consecutive positions from `1` to `5`.
3. Run the same joined, position-ordered query used inside `get_playlist_songs()`. It returns all five songs in the expected order.
4. Call `get_playlist_songs("playlist-id")`.
5. Request the same data through `GET /playlists/playlist-id/songs`.
6. Compare the query result with the service and endpoint results.

The observed result was:

```text
queried_count=5
queried_titles=['Track 1', 'Track 2', 'Track 3', 'Track 4', 'Track 5']

service_count=4
service_titles=['Track 1', 'Track 2', 'Track 3', 'Track 4']

http_status=200
http_count=4
```

I also ran the two targeted playlist tests:

```text
tests/test_playlists.py::test_playlist_returns_all_songs       FAILED: assert 4 == 5
tests/test_playlists.py::test_playlist_returns_songs_in_order  FAILED: Track 5 is missing
```

The database query and `position` ordering are correct. The loss occurs afterward when the return expression iterates over `songs[:-1]`, that slice contains every element except the final one. Because the function still returns a valid list and the endpoint responds with HTTP 200, `Track 5` is omitted silently rather than producing an error.
