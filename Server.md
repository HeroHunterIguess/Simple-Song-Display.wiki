# Simple Song Server specifics

***This is outdated as of v0.2.0, it will be updated soon.***

The Simple Song Server runs on a Linux computer and uses `playerctl` through a `subprocess` call to get information about the media currently playing. `playerctl` retrieves information about what is currently playing, and the server and assumes it is a song. 

The server hosts this information on a TCP socket on port 7463. Each 0.4 seconds it retrieves the information, formats it and sends it to the connected client. 

The current server only supports a single client at a time. 

## Information format

The information is encoded with UTF-8, and is sent as one large message. 

- title
- artist
- artURL
- length
- is_playing
- album
- position

**Each of these pieces of information is separated by a newline (\n) character.**

- artURL is the url to the album cover art. The link is sent as text for that.
- length is the total length of the song in seconds.
- is_playing is either `True` or `False`.
- position is the current player position in the song, also in seconds.

The rest is self explanatory.

**If no song is currently playing, all this data is set to just be "null_data".**

## Miscellaneous info

Untested music players may cause issues with the data (if the player does not provide certain things to `playerctl`) and cause a crash on the server end.

