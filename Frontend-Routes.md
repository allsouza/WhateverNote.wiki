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
* `/notes`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm` for the first note
* `/notes/:id`
  * `NotesIndex`
    * `NotesIndexItem`
  * `NoteEditForm`
* `/notebooks/index`
  * `NotebookIndex`
    * `NotebookIndexItem`
       * `NotebookNotes`
          * `NotebookNotesItem`
* `/notebooks/:id/notes`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm` for the first note
* `/notebooks/:id/notes/:id`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm`
* `/tags/:id/notes`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm` for the first note
* `/tags/:id/notes/:id`
  * `NotesIndex`
     * `NotesIndexItem`
  * `NoteEditForm`

Tags index, new/edit Notebooks are modals.