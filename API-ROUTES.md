# User Auth
 * POST /api/auth/signup
   * creating a new user
 * POST /api/auth/login
   * Login a user
 * POST /api/auth/logout
   * Logged in user can logout

# Notes
  * GET /api/notes/:userId
    * Get a user's notes data 
  * POST /api/notes/:userId
    * Post a users data to a new note
  * PATCH /api/notes/edit/:noteId
    * Edit a users post data
  * DELETE /api/notes/delete/:noteId
    * Delete a user's note

# Notebooks
  * GET /api/notebooks/:userId
    * Get a user's notes data 
  * POST /api/notebooks/:userId
    * Post a users data to a new note
  * PATCH /api/notebooks/edit/:notebookId
    * Edit a users post data
  * DELETE /api/notebooks/delete/:notebookId
    * Delete a user's note

# Tags
  * GET /api/tags/:userId
    * Get a user's tags data 
  * POST /api/tags/:userId
    * create a new tag
  * PATCH /api/tags/edit/:tagId
    * Edit a user's tag data
  * DELETE /api/tags/delete/:tagId
    * Delete a user's tag