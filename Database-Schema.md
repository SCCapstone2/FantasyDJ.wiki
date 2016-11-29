For our own reference:

Leagues
* `<leagueId1>:` *generated on push* 
  * `name: "Newly Created League"`
  * `users:`
    * `<userId1>: true` *creator*
    * `<userId2>: false` *invited opponent*
* `<leagueId2>:`
  * `name: "League With Playlists"`
    * `<userId1>:`
      * `<songId1>: true`
      * `<songId3>: true`
      * `<songId5>: true`
    * `<userId2>:`
      * `<songId2>: true`
      * `<songId4>: true`
      * `<songId6>: true`

Songs
* `<songId1>:` *spotify songId*
  * `artist: "Song 1 Artist"`
  * `name: "Song 1"`
  * `leagues:` *leagues that have this song in a playlist*
    * `<leagueId2>: true`