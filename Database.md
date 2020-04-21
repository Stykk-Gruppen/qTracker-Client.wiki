### user

***
**privilege** - 0 if the user is a member (default). 1 if the user is an administrator. Has access to the admin page. -1 if the user is banned. 

**canLeech** - 0 if the user can't leech (download the files inside the torrent). 1 if the user can. 

**torrentsLimit** - The number of torrents the user can leech simultaneously. The default is 0 (unlimited). (Never used)

**peersLimit** - The number of different computers the user is allowed to use simultaneously. The default is 0 (unlimited). (Never used)

**torrentPass** - A unique identifier for the user. Each torrent that the user downloads will have the torrent_pass in the announce URL. The user will have the same torrent_pass in every torrent he/she downloads.

### clientTorrents

***

**isActive** - 0 if the user is not active on this torrent. 1 if it's active.

**event** - The torrent event. Can be Start [2], Stop [3], Completed [1] or None [0].

**announced** - The number of times the user has announced this torrent.

**completed** - The numer of times the user has completed this torrent.

**downloaded** - How many bytes has the user downloaded from this torrent.

**left** - How many bytes are left to download.

**uploaded** - How many bytes has the user uploaded for this torrent.

**modifiedTime** - The last time (Unix timestamp) the record was updated (usually when the user announces the torrent)


### files

***

**fileId** - The torrent id (file id).

**infoHash** - The torrent identifier (torrent hash).

**leechers** - The current number of leechers for this torrent.

**seeders** - The current number of seeders for this torrent.

**completed** - The number of times the torrent was fully downloaded (completed download).

**flags** - This field is used to communicate with the tracker. Usable values: 0 - No changes. 1 - Torrent should be deleted. 2 - Torrent was updated.

**modifiedTime** - Modification time (unix timestamp). Time of last seeders/leechers/completed status update (Updated by Tracker). - Thanks to rmlr for this tip

**createdTime** - Creation time (unix timestamp). Timestamp from when the hash/torrent was added (Created by the frontend).- Thanks to rmlr for this tip

### filesUsers

***

**fileId** - The torrent identifier (torrent id).

**userId** - The user identifier (user id).

**active** - 0 if the user is not active on this torrent. 1 if it's active.

**announced** - The number of times the user announced this torrent.

**completed** - 0 if the user hasn't completed the torrent. 1 if the user has completed (has downloaded the torrent completely)



