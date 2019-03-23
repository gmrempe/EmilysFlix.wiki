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

### Profiles
* GET api/:user-id/profiles     return list of profiles for one user
* GET api/:user-id/profiles/:profile-id      return one user profile
* POST api/:user-id/profiles      create a user profile
* PATCH api/:user-id/profiles/:profile-id      update a user profile
* DELETE api/:user-id/profiles/:profile-id      destroy a user profile

### Videos
* GET api/videos      return list of videos
* POST api/videos      add video
* GET api/videos/:video-id      return video
* PATCH api/videos/:video-id      update video
* DELETE api/videos/:video-id      remove video

### Genres
* GET api/genres      return list of genres
* POST api/genres      add genre
* PATCH api/genres      update genre
* DELETE api/genres      remove genre
* GET api/video-genres/:video-id      return list of genres for a video
* POST api/video-genres/:video-id      add genre to video
* DELETE api/video-genres/:video-id      remove genre from video

### MyList
* GET api/user-profiles/:profile-id/my-list      return list of video_ids
* GET api/user-profiles/:profile-id/my-list/:video_id      return video_id
* POST api/user-profiles/:profile-id/my-list      add video_id to MyList
* DELETE api/user-profiles/:profile-id/my-list      remove video_id from MyList

### Likes
* POST api/videos/:video-id/likes      like/dislike a video
* DELETE api/videos/:video-id/likes      remove like/dislike from a video