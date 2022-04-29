
![Screen Shot 2022-04-29 at 11 31 12 AM](https://user-images.githubusercontent.com/95456194/166003840-7042b76d-8c78-4d46-bb32-c0fbd9934b24.png)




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

Ref: "users"."id" < "albums"."userId"


Ref: "users"."id" < "songs"."userId"

Ref: "users"."id" < "comments"."userId"

Ref: "songs"."id" < "comments"."songId"

Ref: "users"."id" < "playlists"."userId"

Ref: "playlists"."id" < "joinSongsPlaylists"."playlistId"

Ref: "songs"."id" < "joinSongsPlaylists"."songId"

Ref: "users"."id" < "likes"."userId"

Ref: "songs"."id" < "likes"."songId"