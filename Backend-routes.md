# Backend routes

## HTML
  *  `GET StaticPagesController#root`

## API Endpoints
### users
  *  `POST /api/users` - sign up

### session
  *  `POST /api/session` - log in
  *  `DELETE /api/session` - log out

### projects
  *  `GET /api/projects` <- pass user id - projects homepage
  *  `GET /api/projects/${projectId}` - project home if logged in and subscribed
  *  `POST /api/projects` <- pass project - create project

### messages
  *  `GET /api/projects/${projectId}/messages` - all messages from specified project if subscribed
  *  `GET /api/projects/${projectId}/messages/${messageId}` - specified message if subscribed to project
  *  `POST /api/projects/${projectId}/messages` - posts message
  *  `DELETE /api/projects/${projectId}/messages/${messageId}` - deletes message if logged in and author