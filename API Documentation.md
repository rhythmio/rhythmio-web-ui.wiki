The REST Interface for Rhythm/io is used to access and control the server 
application.

System
--------------------------------------------------------------------------------

* Settings


Library
--------------------------------------------------------------------------------

The library is a collection of media files.

[**TODO** Decide whether the user can switch between multiple libraries or everything
is inside a single library.]


### Albums

Albums are a component to group files together. An album contains one or more
tracks in at least one section. Albums are of a specific type which is not to
be missinterpred with the mime type.

#### List all albums

	GET /library/albums.json

Lists all albums available in the library. The information about the included
tracks are not included and must be requested separately.

```json
[
  {
    "id": "asdf",
    "title": "Appetite for Destruction",
    "artist": "Guns N’ Roses",
    "released": "1987",
    "genres": ["Metal"],
    "type": "MUSIC_ALBUM",
    "artwork": {
      "w32": "http://rhythmio/artwork/asdf_w32.png",
      "w64": "http://rhythmio/artwork/asdf_w64.png",
      "w128": "http://rhythmio/artwork/asdf_w128.png",
      "w500": "http://rhythmio/artwork/asdf_w500.png"
    },
    "isCompilation": false,
    "sections": 1,
    "trackCount": 12,
    "length": 3222
    }
]
```


### Tracks

A track is always part of an album. Since a library may vary between a few
and hundred thousands of tracks the UI will load albums first and load
information about tracks as required.

#### List all tracks

	GET /library/tracks.json

#### List all tracks of an album

	GET /library/albums/<album_id>/tracks.json


### Playlists

A playlist is a custom group of tracks that is defined by the user or created
on the fly according to defined parameters without touching albums.

#### Get all playlists

	GET /library/playlists

Player
--------------------------------------------------------------------------------


Services
--------------------------------------------------------------------------------

