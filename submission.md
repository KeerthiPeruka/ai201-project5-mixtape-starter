# Project 5: Mixtape Bug Hunt

## AI Usage

I used AI primarily to understand the codebase and explain code that I had already identified. During codebase orientation, I asked AI to trace how requests moved from the route files to the corresponding service files, which helped me create my codebase map.

While debugging, I used AI to explain specific pieces of logic. For the playlist bug, I asked what edge cases could cause a function to return fewer items than expected, which led me to inspect the return statement in get_playlist_songs(). For the listening streak bug, I asked how datetime.weekday() behaves after narrowing the issue to the date comparison. I also compared the add_to_playlist() and rate_song() functions to understand why one created notifications while the other did not.

I used AI to better understand the existing code, but I determined the final fixes by tracing the relevant service functions and testing the changes myself.

## Codebase Map
The Mixtape application follows a layered architecture consisting of models, routes, and services.

app.py creates the Flask application, initializes the database, and registers the application's routes.
models.py defines the SQLAlchemy models used throughout the application, including users, songs, playlists, playlist entries, ratings, notifications, and listening events.
routes/songs.py handles song sharing, searching, and rating requests.
routes/playlists.py manages playlist creation and playlist retrieval.
routes/users.py manages user profiles, listening streaks, and notifications.
routes/feed.py provides the activity feed and the "Friends Listening Now" feature.

The application's business logic is contained in the services directory.

streak_service.py calculates and updates listening streaks.
playlist_service.py retrieves playlists and playlist songs.
notification_service.py creates and retrieves notifications.
search_service.py performs song searching.
feed_service.py generates the activity feed.

## Data Flow Example: Song Rating
When a user rates a song, the request is sent to POST /songs/<song_id>/rate, which is handled by routes/songs.py. The route validates the request and calls the appropriate function in notification_service.py. The service stores the rating in the database, creates a notification for the original song owner when appropriate, and returns the result back to the route, which sends the response to the client.

## Data Flow Example: Playlist Retrieval

When a user views a playlist, the request is handled by routes/playlists.py, which calls get_playlist_songs() in services/playlist_service.py. The service queries the playlist entries, joins them with the songs table, orders the songs by their playlist position, converts the results into dictionaries, and returns them to the route before the response is sent back to the user.

One design pattern I noticed before beginning the bug fixes is that the route files remain lightweight while almost all business logic lives inside the service layer. Because of this separation, debugging was most effective by tracing requests from the route into the corresponding service function.

## Root Cause Analysis

## Project Issue #5: The last song in a playlist never shows up

## How I Reproduced It

I ran python3 -m pytest tests/test_playlists.py. The tests failed because a playlist containing five songs only returned four songs. Both the playlist length test and the ordering test failed.

## How I Found the Root Cause

I followed the request flow from the README by tracing playlist retrieval from routes/playlists.py into services/playlist_service.py. I first confirmed that the SQL query correctly retrieved every playlist song. Since the database query appeared correct, I examined how the query results were returned and noticed the list slicing operation immediately before the return statement.

## The Root Cause

Inside get_playlist_songs(), the function returned songs[:-1]. The slice [:-1] removes the final element from the list. Although the database query returned every song correctly, the final song was always discarded before the response was sent, causing every playlist to be missing its last song.

## My Fix and Side Effect Check

I removed the unnecessary slice and returned the complete songs list instead. After making the change, I reran python3 -m pytest tests/test_playlists.py, and all playlist tests passed. I also confirmed that playlist ordering remained correct, ensuring the fix only restored the missing final song without affecting song order.

## Project Issue #1: My listening streak keeps resetting
## How I Reproduced It

I ran python3 -m pytest tests/test_streaks.py. The Sunday streak test failed because listening on Saturday followed by Sunday reset the streak to 1 instead of increasing it to 2.

## How I Found the Root Cause

I traced the listening streak functionality into services/streak_service.py and reviewed the update_listening_streak() function. I examined each condition that determined whether a streak should increment or reset. The weekday comparison immediately stood out because it handled Sundays differently from every other day.

## The Root Cause

The condition days_since_last == 1 and today.weekday() != 6 prevented the streak from increasing when the current day was Sunday because datetime.weekday() returns 6 for Sundays. As a result, consecutive listening from Saturday to Sunday always triggered the reset path instead of the increment path.

## My Fix and Side Effect Check

I removed the unnecessary Sunday restriction so the streak increments whenever exactly one calendar day has passed since the previous listening event. After making the change, I reran python3 -m pytest tests/test_streaks.py, and all streak tests passed. I also ran the full test suite to confirm that first-time listeners, multiple listens on the same day, and skipped-day streak resets continued to behave correctly.


## Project Issue #4: I got notified when a friend added my song to a playlist but not when they rated it

## How I Reproduced It

I reviewed the project issue description and compared the expected notification behavior with the implementation in services/notification_service.py. I observed that adding a song to a playlist created a notification for the original song owner, while rating a song only saved the rating and did not create any notification.

## How I Found the Root Cause

I traced the rating request from routes/songs.py to the rate_song() function in services/notification_service.py. I then compared that function with add_to_playlist(), since both features should notify the original song owner. While add_to_playlist() called create_notification(), rate_song() saved the rating and returned immediately. Comparing these two similar code paths confirmed that the notification step was missing.

## The Root Cause

The rate_song() function created or updated the rating in the database but never called create_notification(). Because that function call was missing, users who shared songs never received a notification when another user rated one of their songs, even though notifications worked correctly for playlist additions.

## My Fix and Side Effect Check

I added a call to create_notification() after the rating was successfully saved while preventing users from receiving notifications for rating their own songs. After making the change, I reran the complete test suite using python3 -m pytest tests/. All 13 tests passed, confirming that the notification change did not affect playlist retrieval, song searching, or listening streak functionality.

## Git Commit History

## Output from git log --oneline : 

![alt text](<Separate commits.png>) 
