Component overview:
* `Root`
* * `App`
* * * `NavBar`
* * * * `Settings`

Frontend routes:
* `/`
*  * `Splash`
* `/:userId`
*  * `Homepage`
* `/:userId/settings`
*  * `Log out`
* `/login` & `/signup` (Basecamp outsources their login to another site)
*  * `LoginForm`
*  * `SignupForm`
* `/:userId/projects/:projectId`
*  * `ProjectHome`
* `/:userId/projects/:projectId/buckets/message_boards/:messageboardId`
*  * `ProjectMessageboard`
* `/:userId/projects/:projectId/buckets/todos/`
*  * `To Do List`