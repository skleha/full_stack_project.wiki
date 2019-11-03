

  * `Root`
    * `App`
      * `NavBar`
      * (main content goes here)
      * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

  * `/`
    * Splash
___________________

  * `/login`
    * SessionForm

  * `/signup`
    * SignupForm
___________________
  * `/notes`
    * NoteIndex
      * NoteIndexItem

  * `/notes/new`
    * `NoteForm`

  * `/notes/:noteId`
    * NoteShow

  * `/notes/:noteId/edit`
    * NoteForm
___________________
  * `/labels`
    * labelIndex
      * labelIndexItem

  * `/labels/new`
    * LabelForm

  * `/labels/:labelId/edit`
    * LabelForm
___________________