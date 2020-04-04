```javascript
{
  entities : {
    users : {
      1 : {
        id : 1,
        username : "cleopatra2035",
        email : "cleopatra2035@gmail.com"
      },
      2 : {
        id : 2,
        username : "greenvillain",
        email : "geevee@gmail.com"
      },
      3 : {
        id : 3,
        username : "quell",
        email : "quellcristfalconer@gmail.com"
      }
    },
    artists : {
      4 : {
        id : 4,
        name : "Grateful Dead",
        username : "gratefuldead",
        email : "thegratefuldead@gmail.com",
        releasedAlbumIds : [11]
      },
      5 : {
        id : 5,
        name : "Martyn",
        username : "martyn3024",
        email : "thisismartyn@gmail.com",
        releasedAlbumIds : [12]
      },
      6 : {
        id : 6,
        name : "Burial",
        username : "therealburial",
        email : "burial@co.uk",
        releasedAlbumIds : [13]
      }
    },
    albums : {
      11 : {
        id : 11,
        name : "Cornell 5/8/77",
        artistId : 4,
        trackIds : [7]
      },
      12 : {
        id : 12,
        name : "Great Lengths",
        artistId : 5,
        trackIds : [8]
      },
      13 : {
        id : 13,
        name : "Untrue",
        artistId : 6,
        trackIds : [9]
      }
    },
    tracks : {
      7 : {
        id : 7,
        name : "New Minglewood Blues",
        ord : 1,
        artistId : 4,
        albumId: 11
      },
      8 : {
        id : 8,
        name : "Vancouver",
        ord : 6,
        artistId : 5,
        albumId: 12
      },
      9 : {
        id : 6,
        name : "In McDonalds",
        ord : 7,
        artistId : 6,
        albumId: 13
      }
    }
  },
  ui : {
    loading : true/false,
    modal : carouselPlayer
  },
  errors : {
    loginUsername : ["We didn't recognize that username. Please try again."],
    loginPassword : ["Incorrect password. Please try again."]
  },
  session : { currentUserId: 2 }
}
```