# Frontend Routes
* `Root`
   * `App`
     * `Main Component`

When logged in, the routes will be as follows:

* `/servers`
  * `serverList`
    * `serversListItem`
  * `/servers/:id`
    * `profileComponent`
  * `/servers/:userId`
    * `DirectMessagesIndex`
    * `NewMessageForm`
    * `EditMessageForm`
* `/channels`
  * `/channels/:id`
  * `MessagesIndex`
    * `NewMessageForm`
    * `EditMessageForm`

When logged out, the routes will be as follows:

* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`