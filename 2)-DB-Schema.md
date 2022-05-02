
![Screen Shot 2022-05-02 at 8 49 26 AM](https://user-images.githubusercontent.com/95456194/166265050-7a73f48e-6358-4660-b3fa-dcef5e8d3332.png)




//// -- LEVEL 1 //// -- Tables and References

Table users {
  id serial
  username varchar(30)
  email carchar(256)
  hashedPassword string
  createdAt timestamp
  updatedAt timestamp
  
}

Table albums {
id serial
userId int
albumName varchar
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
songName varchar
createdAt timestamp
updatedAt timestamp
}

Table comments {
id serial
userId int
songId int
body text
createdAt timestamp
updatedAt timestamp
}

// many to many with songs
Table playlists {
id serial
userId int
playlistName varchar(50)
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
genreName varchar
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