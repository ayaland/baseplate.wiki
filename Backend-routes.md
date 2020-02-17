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
  *  `GET /api/projects/${id}` - project home if logged in and subscribed
  *  `GET /api/projects` <- pass user id - homepage
  *  `POST /api/projects` <- pass project - create project