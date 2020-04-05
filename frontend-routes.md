# Frontend Routes
Our components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfileComponent`
    * `CollectionIndex`
        * `CollectionIndexItem`
* `/artists/:artistId`
    * `MusicIndex`
        * `MusicIndexItem`
    * `MerchIndex`
        * `MerchIndexItem`
* `/albums/new`
    * `AlbumForm`
* `/albums/:albumId`
    * `AlbumShow`
* `/albums/:albumId/edit`
    * `AlbumForm`
* `/tracks/new`
    * `TrackForm`
* `/tracks/:trackId`
    * `TrackShow`
* `/tracks/:trackId/edit`
    * `TrackForm`