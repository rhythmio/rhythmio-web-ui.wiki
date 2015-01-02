The REST Interface for Rhythm/io is used to access and control the server 
application.

System
--------------------------------------------------------------------------------

* Settings


Library
--------------------------------------------------------------------------------

### Albums

The library is build arround albums. An album could be a set of music songs or
an audio book. It could also be a tv show with multiple
seasons.

#### List all albums

	GET /library/albums/

Lists all albums available in the library. The information about the included
tracks are not included and must be requested separately.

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
	    },
	]


Player
--------------------------------------------------------------------------------


Services
--------------------------------------------------------------------------------

