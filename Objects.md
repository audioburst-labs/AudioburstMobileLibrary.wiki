# Playlist
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| id              | String          | Id of Playlist                            |
| name            | String          | Name of Playlist                          |
| query           | String          | The query that was used for searching     |
| bursts          | Array of [Burst](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#burst)  | List of bursts that composes the response |
| playerSessionId | PlayerSessionId | Unique id of the Playlist                 |

# Burst
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| id | String | Burst id |
| title | String | The burst title |
| creationDate | String | Burst creation date in iso8601 |
| duration | [Duration](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#duration) | Duration of burst |
| sourceName | String | Source name |
| category | Optional String | Category burst is classified for |
| playlistId | Long | The query id that was made for this response |
| showName | String | Show name of the burst |
| streamUrl | Optional String | Url of this burst in HLS format |
| audioUrl | String | Url of this burst in mp3 format |
| imageUrls | Array of String | Array of Urls for an image corresponding to the burst |
| source | [BurstSource](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#burstsource) | Burst source information |
| shareUrl | String | Generated url that can be used to share this burst |
| keywords | Array of String | List of keywords in the burst |
| isAdAvailable | Boolean | Information if you can get advertisement for the burst | 
## BurstSource
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| sourceName | String| Source name |
| sourceType | Optional String | Source Type: Radio or Podcast |
| showName | String | Show name of the burst |
| durationFromStart | [Duration](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#duration) | Burst start time in source |
| audioUrl | Optional String | Source audio file url |
## Duration
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| seconds | Double | The value of this duration expressed as a number of seconds |
| milliseconds | Double | The value of this duration expressed as a number of milliseconds |

# PendingPlaylist
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| isReady | Boolean | Informs if the playlist is ready or it is still loading |
| playlist | [Playlist](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#playlist) | Requested playlist |

# PlaylistInfo
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| section | String | Name of the section that this playlist belongs to |
| id | Int | Id of the playlist |
| name | String | Name of the playlist |
| description | String | Description of the playlist |
| image | String | Url for an image corresponding to the playlist |
| squareImage | String | Url for a squared image corresponding to the playlist |
| url | String | Url that can be used to retrieve playlist information |

# UserPreferences
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| id | String | Id of the preference |
| userId | String | Id of the user whose those preferences are |
| location | Optional String | Geolocation of to the source |
| sourceType | String | Type of the source |
| preferences | Array of [Preference](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#preference) | List of the user preferences |
## Preference
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| name | String | Name of the preference |
| source | String | Source of the preference |
| take | Int |  |
| offer | Int |  |
| keys | Array of [Key](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#key) | List of keys of the preference |
| iconUrl | Optional String | Url of the corresponding icon |
## Key
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| key | String | Name of the key |
| segCategory | String | Category of the key |
| source | String | Source of the key |
| sourceId | Int | Id of source of the key |
| position | Int | Position of the key in list |
| selected | Boolean | Information if the key is selected |

# PlaybackState
| Key             | Value type      | Value description                         |
|-----------------|-----------------|-------------------------------------------|
| url | String | Url of the media that currently is being played |
| positionMillis | Long | Current media position in milliseconds |
