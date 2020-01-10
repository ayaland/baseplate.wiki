Component overview:
* `Root`
* * `App`
* * * `NavBar`

Frontend routes:
* `/`
*  * `Splash`
* `/:userId`
*  * `Homepage`
* `/login` & `/signup` (Basecamp outsources their login to another site)
*  * `LoginForm`
*  * `SignupForm`
* `/:userId/projects/:projectId`
*  * `ProjectHome`
* `/:userId/projects/:projectId/buckets/message_boards/:messageboardId`
*  * `ProjectMessageboard`