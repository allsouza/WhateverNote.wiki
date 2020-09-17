# Frontend Routes

## Components
* `Root`
  * `App`
    * `Nav-Bar`
    * `routed components`

## Routes
* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignUpForm`
* `/index`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm` for the first note
* `/index/:noteId`
  * `NotesIndex`
  * `NoteEditForm`
* `/notebooks/index`
  * `NotebookIndex`
    * `NotebookIndexItem`
       * `NotebookNotes`
          * `NotebookNotesItem`
* `/notebooks/:id`
  * `NotesIndex`
     * `NotesIndexItem`
     * `NoteEditForm`
* `notes/:id`
  * `NoteEditForm` takes over Nav-Bar as the only component in screen
* `tags/:id`
  * `NotesIndex`
     * `NoteEditForm`

Tags index, new/edit Notebooks are modals.