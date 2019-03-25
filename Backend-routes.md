## HTML

* GET/ StaticPagesController#root

## API EndPoints

### Users
* GET api/users      return user information
* POST api/users      create user 
* PATCH api/users/:user-id      update user information

### Session
* POST api/session      log in user
* DELETE api/session      log out user

### Videos
* GET api/videos      return list of videos
* GET api/videos/:video-id      return video

### Genres
* GET api/genres      return list of genres
* GET api/video-genres/:video-id      return list of genres for a video

### MyList
* POST api/user-profiles/:profile-id/my-list      add video_id to MyList
* DELETE api/user-profiles/:profile-id/my-list      remove video_id from MyList

### Likes
* POST api/videos/:video-id/likes      like/dislike a video
* DELETE api/videos/:video-id/likes      remove like/dislike from a video