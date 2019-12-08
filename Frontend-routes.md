Components will be displayed as follows
* `Root`
  * `App`
    * `Dashboard`
    * `Main` (holds all posts)

Routes

* `/`
  * `Splash Screen`
* `/login`
  * `Create Session Form`
* `/signup`
  * `Create User Form`
* `/users/:userId`
  * `Users Show Page`
* `/users/:userId/:postId`
  * `Posts Show Page`
* `/posts/:postId`
  * `Posts Show Page`
* `/dashboard`
  * `/new/text`
    * `TextForm`
  * `/new/photo`
    * `PhotoForm`
  * `/new/quote`
    * `QuoteForm`
  * `/new/link`
    * `LinkForm`
  * `/new/audio`
    * `AudioForm`
  * `/new/video`
    * `VideoForm`
* `/main`
  * `PostIndex`
* `/aspirations (likes)`
  * `PostIndex` shows index of only posts you liked
* `/daydreamers (follows)`
  * `UserIndex` shows index of users you follow

