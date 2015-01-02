The REST Interface for Rhythm/io is used to access and control the server 
application.

System
--------------------------------------------------------------------------------

* Settings


Library
--------------------------------------------------------------------------------

The library is a collection of media files.

TODO Decide whether the user can switch between multiple libraries or everything
is inside a single library.


### Albums

Albums are a component to group files together. An album contains one or more
tracks in at least one section. Albums are of a specific type which is not to
be missinterpred with the mime type.

#### List all albums

	GET /library/albums/

Lists all albums available in the library. The information about the included
tracks are not included and must be requested separately.

```json
[
  {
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


Player
--------------------------------------------------------------------------------


Services
--------------------------------------------------------------------------------




