Component overview:
* `Root`
* * `App`
* * * `NavBar`
* * * * `Settings`

Frontend routes:
* `/`
*  * `Splash` - if not logged in
* `/`
*  * `Homepage` - if logged in
* `/`
*  * `Log out` - dropdown menu
* `/login` & `/signup` (Basecamp outsources their login to another site)
*  * `LoginForm`
*  * `SignupForm`
* `/projects/:projectId`
*  * `ProjectHome`
* `/:userId/projects/:projectId/messages/`
*  * `ProjectMessageboard`
* `/:userId/projects/:projectId/todos/`
*  * `To Do List`