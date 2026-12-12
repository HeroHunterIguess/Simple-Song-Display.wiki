# Simple Song Server specifics

The Simple Song Server runs on a Linux computer and uses `playerctl` through a `subprocess` call to get information about the media currently playing. `playerctl` retrieves information about what is currently playing, and the server assumes it is a song. 

The server hosts this information on a TCP socket on port 7463. Each 0.4 seconds it retrieves the information, then will determine if anything (other than position, less than 1 second) has changed, and if so formats it and sends it to the client in one of two primary types of packets. 

The current server only supports a single client at a time. 

## Information format

The information is encoded with UTF-8, and is sent as one large message. 

There are 3 different packets the server can send:
s, n, or o

"s" is the packet that sends information of a new song coming on. It is in the following format:
```
s\n
is_playing\n
title\n
artist\n
artURL\n
album\n
length\n
position\n
```

- artURL is the url to the album cover art. The link is sent as text for that.
- length is the total length of the song in seconds.
- is_playing is either `True` or `False`.
- position is the current player position in the song, also in seconds.

The rest is self explanatory.

***If the media player is closed, and the server detects that now nothing is playing, then all of this info will be sent as "null_data"***

***

"n" is the next most common packet, which is sent whenever a song is either paused, or the position changes by more than 1 second. It is sent with the following format:
```
n\n
position\n
is_playing\n
```

***

Finally, the simplest packet is "o". 
Right before a server goes offline it sends just an "o" to indicate that the client can disconnect.

***

If a song is playing as normal, then nothing will be sent.

## Miscellaneous info

Untested music players may cause issues with the data (if the player does not provide certain things to `playerctl`) and cause a crash on the server end.

