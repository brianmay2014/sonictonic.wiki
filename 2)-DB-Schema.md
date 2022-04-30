
<img width="1089" alt="Screen Shot 2022-04-30 at 4 28 01 PM" src="https://user-images.githubusercontent.com/95456194/166125902-025a9dbc-ee5c-4b76-9d99-6e2b6e803e13.png">



//// -- LEVEL 1
//// -- Tables and References

Table users {
  id serial [pk, increment]
  username varchar(30)
  email carchar(256)
  hashedPassword string
  createdAt timestamp
  updatedAt timestamp
}

Table albums {
  id serial [pk, increment]
  userId int
  title varchar
  imageUrl varchar
  createdAt timestamp
  updatedAt timestamp
}

Table songs {
  id serial [pk, increment]
  userId int
  url varchar
  albumId int
  genreId int
  title varchar
  createdAt timestamp
  updatedAt timestamp
}

Table comments {
  id serial [pk, increment]
  userId int
  songId int
  body text
  createdAt timestamp
  updatedAt timestamp
}

// many to many with songs
Table playlists {
  id serial [pk, increment]
  userId int
  title varchar(50)
  createdAt timestamp
  updatedAt timestamp
}

Table joinSongsPlaylists {
  id serial
  songId int
  playlistId int
}

Table likes {
  id serial
  userId int
  songId int
  like boolean
}

Table genre {
  id serial
  name varchar
}

Ref: "users"."id" < "albums"."userId"


Ref: "users"."id" < "songs"."userId"

Ref: "users"."id" < "comments"."userId"

Ref: "songs"."id" < "comments"."songId"

Ref: "users"."id" < "playlists"."userId"

Ref: "playlists"."id" < "joinSongsPlaylists"."playlistId"

Ref: "songs"."id" < "joinSongsPlaylists"."songId"

Ref: "users"."id" < "likes"."userId"

Ref: "songs"."id" < "likes"."songId"

Ref: "albums"."id" < "songs"."albumId"

Ref: "genre"."id" < "songs"."genreId"