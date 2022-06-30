This is our third and final sprint, which ran from March 14 - March 25, 2022.

We created some artifacts as this was our final sprint and submission:

**Installer for Linux:**

[paninotesclient_1.3-RELEASE-1_amd64.deb](https://git.uwaterloo.ca/k348li/398-team-project/-/raw/master/ReleaseJars/paninotesclient_1.3-RELEASE-1_amd64.deb)

**Client Source Jar:**

[PaninotesClient-1.0-SNAPSHOT-all.jar](https://git.uwaterloo.ca/k348li/398-team-project/-/raw/master/ReleaseJars/PaninotesClient-1.0-SNAPSHOT-all.jar)

**Server Jar File:**

[PaninotesServer-0.0.1-SNAPSHOT.jar](https://git.uwaterloo.ca/k348li/398-team-project/-/raw/master/ReleaseJars/PaninotesServer-0.0.1-SNAPSHOT.jar)

This sprint included the following functionality:
- Code block & Syntax highlighting using the hilite.me API
- Make the note and notebook pane scrollable for a long list of notes and notebooks
- Persist the window size and position, and theme for when the user next opens the app
- Exporting the note as a PDF
- Add icons to each opened note to signal backed up notes and notebooks
- Enhanced usage statistics for word count, paragraph count, and timestamp for when last backed up
- Fix the save on close confirmation to also prompt when closing a tab
- Add ability to delete notes and notebooks
- Store the user's note and notebooks in a local .paninotes folder in their home directory
- Various bug fixes, polishing, and code refactoring

<details>
<summary>40 Issues closed</summary>

3	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/3	Window should be resizable, and we can restore the previous size and position	Closed	"'- [ ] As a minimum functionality, we want to be able to resize the window. 

- [ ] We also want to save the size and position of the window and restore it when the app is relaunched."	Kelly Jia

17	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/17	Find and replace functionality	Closed	"'- [ ] Users should be able to search for text within a page

- [ ] Users should be able to replace instances of a string of text with another"	Kevin Li

18	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/18	Sort Notes Functionality	Closed	"'- [ ] Sort the files to how the users want them (Ex. alphabetically, last edited, date created, etc) 

- [ ] Sort button where we can see all the files/folders"	Gillian Xu

22	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/22	Code block highlighting	Closed	"'- [x] Research Available libraries and resources

- [x] Changes the font to a programming font 

- [x] Syntax highlighting ( Get a list of reserved keywords) 

- [x] Code indentation"	Cotapher Xie

24	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/24	File Exporting	Closed	"'- [ ] Users can choose what type of document to export their file as (ex. PDF)

- [x] Saves file locally"	Gillian Xu

39	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/39	Templates	Closed		Kevin Li

58	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/58	Setup class CustomHTMLEditor	Closed	"'- [ ] Add Styling

- [x] custom buttons"	Cotapher Xie

59	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/59	Finalize welcome screen design	Closed		Kevin Li

67	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/67	Prompt save on close only if we made changes	Closed	'- When closing the app, only prompt the save on close dialog if we actually have unsaved changes in the notes	Kelly Jia

69	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/69	bug: windows aerosnap crashes other OS's	Closed		Kevin Li

72	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/72	Scrollable notebook side pane	Closed		Cotapher Xie

73	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/73	Signal backed up notes and notebooks on ui	Closed	three states, backedup, not backedup, out of sync	Cotapher Xie

74	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/74	Timestamp on last backed up	Closed		Cotapher Xie

75	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/75	Config file for preserving app state	Closed	"'- [x] Preserve window size

- [ ] Preserve notebook/note order

- [ ] List for recently edited notes"	Kevin Li

76	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/76	Statistics Upgrade	Closed		Gillian Xu

77	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/77	Create UI buttons for functionailty	Closed		Cotapher Xie

78	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/78	Restore theme from config	Closed		Kevin Li

79	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/79	Save note when switching tab	Closed	'- Currently, if you edit a note, and then switch a tab, the changes do not get saved. We should save the note when opening another tab	Kelly Jia

80	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/80	Deleting notes and notebooks	Closed	"' - Potential idea: in the note/notebook pane, add an x beside the name where you can delete the notebook/note when clicking on the x

- Or: when right clicking the note/notebook in the pane, we show a menu that has a delete option"	Kelly Jia

81	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/81	Delete unused code	Closed		Cotapher Xie

82	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/82	Reformat files	Closed		Cotapher Xie

83	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/83	Add error popups when we get errors from servers	Closed	"'- When making server requests, we're currently just printing out an error

- We should show an error popup instead, so the user knows an error happened, and they aren't confused when just nothing happens"	Kelly Jia

84	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/84	Unit tests	Closed		Cotapher Xie

85	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/85	Packaging application to jar	Closed		Cotapher Xie

87	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/87	Fix glitches	Closed		Cotapher Xie

89	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/89	Fix intellij warnings	Closed		Cotapher Xie

91	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/91	Prompt save on tab close	Closed		Kevin Li

92	https://git.uwaterloo.ca/k348li/398-team-project/-/issues/92	Change file paths to be not hardcoded	Closed		Kevin Li
</details>












<details>
<summary>146 commits during the sprint click to expand</summary>

Fri Mar 25 13:10:49 2022 +0000 - Gillian Xu: Merge branch 'replace' into 'master'

Fri Mar 25 09:06:14 2022 -0400 - xu-gillian: add shortcut for find and replace

Fri Mar 25 09:03:37 2022 -0400 - xu-gillian: merge masteR

Fri Mar 25 12:56:52 2022 +0000 - Cotapher Xie: Merge branch 'more-refactor' into 'master'

Fri Mar 25 08:39:59 2022 -0400 - xu-gillian: replace and search

Fri Mar 25 00:10:05 2022 -0400 - Cotapher: Added sorting shortcuts

Fri Mar 25 00:04:45 2022 -0400 - Cotapher: Added some shorcuts

Thu Mar 24 23:52:08 2022 -0400 - Cotapher: Reorganize menus

Thu Mar 24 23:34:29 2022 -0400 - Cotapher: added delete note server test

Thu Mar 24 23:32:48 2022 -0400 - xu-gillian: merge

Thu Mar 24 23:27:13 2022 -0400 - xu-gillian: replace with SPECIAL

Fri Mar 25 03:10:52 2022 +0000 - Cotapher Xie: Merge branch 'Add_popup' into 'master'

Thu Mar 24 23:09:35 2022 -0400 - Cotapher: resolve merge conflicts

Fri Mar 25 03:03:48 2022 +0000 - Cotapher Xie: Merge branch 'testing' into 'master'

Thu Mar 24 22:57:35 2022 -0400 - Cotapher: rename var

Thu Mar 24 22:53:48 2022 -0400 - Cotapher: more error popups

Thu Mar 24 22:38:21 2022 -0400 - Cotapher: add one more popup

Thu Mar 24 22:36:07 2022 -0400 - Cotapher: rename popup

Thu Mar 24 21:39:42 2022 -0400 - Cotapher: resolve redundant var

Thu Mar 24 21:36:52 2022 -0400 - Cotapher: resolve name shadowing

Thu Mar 24 21:32:04 2022 -0400 - Cotapher: Add logging to server

Thu Mar 24 21:26:16 2022 -0400 - Cotapher: Added logging to client

Thu Mar 24 20:56:07 2022 -0400 - Cotapher: Change errors to popups

Thu Mar 24 19:22:12 2022 -0400 - Cotapher: delete note test

Thu Mar 24 19:12:41 2022 -0400 - Cotapher: Put searching and usage into side icons, only display search when note is open

Thu Mar 24 17:39:09 2022 -0400 - Cotapher: Merge branch 'master' into testing

Thu Mar 24 21:37:35 2022 +0000 - Kelly Jia: Merge branch '80-deleting-notes-and-notebooks' into 'master'

Thu Mar 24 17:36:31 2022 -0400 - Kelly Jia: Remove config.json and unused comment

Thu Mar 24 17:33:25 2022 -0400 - Kelly Jia: Fix deleting note, by backing up the notebook again after deleting the note locally

Thu Mar 24 17:32:25 2022 -0400 - Cotapher: notebook and note test

Thu Mar 24 16:39:38 2022 -0400 - Kelly Jia: Delete local notebooks

Thu Mar 24 16:36:15 2022 -0400 - Kelly Jia: Delete the local notes and notebooks files

Thu Mar 24 16:24:56 2022 -0400 - Kelly Jia: Merge branch 'master' into 80-deleting-notes-and-notebooks

Thu Mar 24 16:19:59 2022 -0400 - Kelly Jia: Add delete functions in the backend to delete notebooks and notes

Thu Mar 24 20:07:14 2022 +0000 - Cotapher Xie: Merge branch 'testing' into 'master'

Thu Mar 24 20:01:51 2022 +0000 - Gillian Xu: Merge branch 'sort' into 'master'

Thu Mar 24 15:46:28 2022 -0400 - xu-gillian: delete config

Thu Mar 24 15:36:41 2022 -0400 - xu-gillian: merge master side pane

Thu Mar 24 15:33:42 2022 -0400 - xu-gillian: sort notes

Thu Mar 24 15:22:49 2022 -0400 - xu-gillian: sort notebooks

Thu Mar 24 14:47:47 2022 -0400 - Kelly Jia: Deleting note works on the UI side

Thu Mar 24 14:19:33 2022 -0400 - Kelly Jia: I THINK I fixed this exception with the tabs when closing a notebook.. hopefully

Thu Mar 24 12:39:05 2022 -0400 - Cotapher: These functions could be private

Thu Mar 24 11:51:11 2022 -0400 - Cotapher: more client reformat

Thu Mar 24 11:49:07 2022 -0400 - Cotapher: Remove todos

Wed Mar 23 21:49:41 2022 +0000 - Cotapher Xie: Merge branch 'package_jars' into 'master'

Wed Mar 23 17:48:52 2022 -0400 - Cotapher: fix wrong class name

Wed Mar 23 17:46:02 2022 -0400 - Cotapher: Add jar packaging

Wed Mar 23 21:26:54 2022 +0000 - Kevin Li: Merge branch '92-change-file-paths-to-be-not-hardcoded' into 'master'

Wed Mar 23 21:23:45 2022 +0000 - Cotapher Xie: Merge branch 'fix_unopened_note_backup' into 'master'

Wed Mar 23 17:18:52 2022 -0400 - Kevin Li: app now stores files in USER_HOME/.paninotes

Wed Mar 23 17:14:34 2022 -0400 - Cotapher: fix unopen note backup #87

Wed Mar 23 20:32:01 2022 +0000 - Kevin Li: Merge branch '89-fix-intellij-warnings' into 'master'

Wed Mar 23 16:23:07 2022 -0400 - Kevin Li: fixed most warnings

Wed Mar 23 19:46:00 2022 +0000 - Kevin Li: Merge branch '91-prompt-save-on-tab-close' into 'master'

Wed Mar 23 15:35:47 2022 -0400 - Kevin Li: #67 prompt save on close only if we made changes

Wed Mar 23 15:17:41 2022 -0400 - Kelly Jia: When you open a notebook, you can also delete a notebook from there, and you will go back to the notebook list view

Wed Mar 23 15:16:17 2022 -0400 - Kevin Li: fixed close button doesn't work on save dialog

Wed Mar 23 15:15:49 2022 -0400 - Kevin Li: add save prompt on tab close

Wed Mar 23 14:21:48 2022 -0400 - Kelly Jia: I think I fixed an exception while deleting notebooks with multiple note tabs open

Wed Mar 23 03:47:27 2022 +0000 - Cotapher Xie: Merge branch 'master' into '81-delete-unused-code'

Wed Mar 23 03:46:14 2022 +0000 - Cotapher Xie: Merge branch 'refactor' into 'master'

Wed Mar 23 03:46:02 2022 +0000 - Cotapher Xie: Merge branch '82-reformat-files' into 'master'

Wed Mar 23 03:44:11 2022 +0000 - Cotapher Xie: Merge branch 'master' into '81-delete-unused-code'

Tue Mar 22 23:42:31 2022 -0400 - Cotapher: more code simplification #81

Tue Mar 22 23:37:26 2022 -0400 - Cotapher: reformat server code tests

Tue Mar 22 23:37:03 2022 -0400 - Kelly Jia: Start trying to delete notebooks, but still currently buggy

Tue Mar 22 23:36:57 2022 -0400 - Cotapher: reformat server code and delete sql file

Tue Mar 22 23:35:30 2022 -0400 - Cotapher: more formatting for client code

Tue Mar 22 23:31:56 2022 -0400 - Cotapher: Clean up code for client tests

Tue Mar 22 23:30:46 2022 -0400 - Cotapher: Clean up code for client

Wed Mar 23 03:23:10 2022 +0000 - Cotapher Xie: Merge branch 'windowsize' into 'master'

Wed Mar 23 03:22:25 2022 +0000 - Cotapher Xie: Merge branch 'remove_metadata' into 'master'

Tue Mar 22 23:21:44 2022 -0400 - Cotapher: remove comments and imports

Tue Mar 22 23:18:12 2022 -0400 - Cotapher: remove test send note

Tue Mar 22 23:17:52 2022 -0400 - Cotapher: remove metadata functionality #81

Tue Mar 22 22:59:57 2022 -0400 - Cotapher: remove metadata functionality #81

Wed Mar 23 02:53:14 2022 +0000 - Cotapher Xie: Merge branch 'saved-sync-bug' into 'master'

Tue Mar 22 22:51:19 2022 -0400 - Cotapher: add min size

Tue Mar 22 22:31:41 2022 -0400 - Cotapher: Fix note sync status #87

Wed Mar 23 01:53:43 2022 +0000 - Cotapher Xie: Merge branch '79-save-note-when-switching-tab' into 'master'

Tue Mar 22 21:50:46 2022 -0400 - Cotapher: Merge branch 'master' into 79-save-note-when-switching-tab

Wed Mar 23 01:50:13 2022 +0000 - Gillian Xu: Merge branch 'usage' into 'master'

Tue Mar 22 21:48:14 2022 -0400 - xu-gillian: Merge branch 'master' into usage

Tue Mar 22 21:47:56 2022 -0400 - xu-gillian: delete extra files

Tue Mar 22 21:46:16 2022 -0400 - Kelly Jia: Get left and right mouse clicks on the notebook buttons

Wed Mar 23 01:38:06 2022 +0000 - Cotapher Xie: Merge branch 'master' into '79-save-note-when-switching-tab'

Tue Mar 22 21:35:18 2022 -0400 - Cotapher: fix no such class issue

Tue Mar 22 21:10:12 2022 -0400 - Cotapher: fixed note save after opening new note

Tue Mar 22 17:39:35 2022 -0400 - Cotapher: Issue could have been caused by improper reference

Tue Mar 22 17:35:14 2022 -0400 - Cotapher: remove first model refresh

Tue Mar 22 21:14:39 2022 +0000 - Kevin Li: Merge branch '78-restore-theme-from-config' into 'master'

Tue Mar 22 21:00:18 2022 +0000 - Kelly Jia: Merge branch '72-scrollable-notebook-side-pane' into 'master'

Tue Mar 22 20:59:54 2022 +0000 - Kelly Jia: Merge branch '22-code-block-highlighting' into 'master'

Tue Mar 22 16:38:27 2022 -0400 - Cotapher: Incomplete tried to save note on tab.setOnSelectionChanged

Tue Mar 22 16:36:43 2022 -0400 - Cotapher: Refactor to use CustomHTMLEditor

Tue Mar 22 15:42:26 2022 -0400 - Cotapher: Added restore stats and error handling

Tue Mar 22 19:36:07 2022 +0000 - Cotapher Xie: Merge branch 'signal_ui' into 'master'

Tue Mar 22 15:02:35 2022 -0400 - Kelly Jia: Some cleanup

Tue Mar 22 15:00:15 2022 -0400 - Kelly Jia: Add scrollpane to the vbox with the list of notes and notebooks. Also add some css for when hovering over the ADD NOTEBOOK and ADD NOTE buttons

Tue Mar 22 14:55:43 2022 -0400 - Cotapher: must select notebook and be in notes view to backup

Tue Mar 22 13:54:24 2022 -0400 - Cotapher: fix bug by setting sync status before saving to db

Tue Mar 22 12:49:29 2022 -0400 - Kelly Jia: Attach the popups to the stage to use the flat dialogs

Tue Mar 22 12:38:56 2022 -0400 - Kelly Jia: Add some spacing in the vbox for the syntax highlighting popup

Tue Mar 22 12:35:51 2022 -0400 - Kelly Jia: Show an error dialog when the hilite.me api returns an error

Tue Mar 22 12:26:19 2022 -0400 - Kelly Jia: Fix edgecase where if the user selected some blank lines and tried to insert codeblock into there

Tue Mar 22 12:16:31 2022 -0400 - Kelly Jia: Clean up some of the hilite.me specific code to its own utils class

Tue Mar 22 12:13:46 2022 -0400 - Kelly Jia: Add a map for the languages dropdown to the pyments lexer shortname, so the API can process it properly

Mon Mar 21 23:03:09 2022 -0400 - Kelly Jia: Adding dropdown to choose language, but might need to find the valid lexer names to map to the pygments.lexer

Mon Mar 21 22:44:07 2022 -0400 - Kelly Jia: Some code cleanup and removing commented out blocks of code

Mon Mar 21 17:04:05 2022 -0400 - Kelly Jia: Syntax highlighting now replaces the selected text

Mon Mar 21 15:25:37 2022 -0400 - Kevin Li: theme restores from config

Mon Mar 21 15:23:51 2022 -0400 - Cotapher: remove unused icons

Mon Mar 21 15:15:38 2022 -0400 - Cotapher: fix multi notebook backup status sync

Mon Mar 21 14:52:04 2022 -0400 - Cotapher: restore backup fix sync icons

Mon Mar 21 14:02:31 2022 -0400 - Kelly Jia: Adding custom popup with a textarea in it so users can enter the code they want highlighted

Sun Mar 20 22:57:37 2022 -0400 - Cotapher: Added icon update in the ui, had to refactor passing args to model.openNote

Sun Mar 20 22:56:40 2022 -0400 - Cotapher: add isOpen and Backup State to notes

Sun Mar 20 22:55:10 2022 -0400 - Cotapher: Add enum for backup state

Sun Mar 20 22:54:49 2022 -0400 - Cotapher: add icons for sync status

Sun Mar 20 22:54:18 2022 -0400 - Cotapher: Refactor to use mutable list

Mon Mar 21 02:52:33 2022 +0000 - Kelly Jia: Merge branch '22-code-block-highlighting' into 'master'

Mon Mar 21 02:51:59 2022 +0000 - Cotapher Xie: Merge branch '74-timestamp-on-last-backed-up' into 'master'

Sun Mar 20 22:51:12 2022 -0400 - Cotapher: Extract save note

Sun Mar 20 16:43:25 2022 -0400 - Kelly Jia: Remove unused file

Sun Mar 20 16:42:35 2022 -0400 - Kelly Jia: Fix comment about jmetro icons, find code block icon, remove config.json

Sun Mar 20 16:36:04 2022 -0400 - Kelly Jia: Merge branch '22-code-block-highlighting' of git.uwaterloo.ca:k348li/398-team-project into 22-code-block-highlighting

Sun Mar 20 16:06:56 2022 -0400 - Kelly Jia: Merge branch 'master' into 22-code-block-highlighting

Sun Mar 20 16:02:10 2022 -0400 - Kelly Jia: Remove old texthighlighter stuff

Sun Mar 20 16:00:04 2022 -0400 - Kelly Jia: Remove test notebooks, and add some more testing stuf

Sun Mar 20 13:58:58 2022 -0400 - Cotapher: Added timestamp of when last backedup

Fri Mar 18 20:44:36 2022 +0000 - Kevin Li: Merge branch '3-restore-window' into 'master'

Fri Mar 18 16:40:56 2022 -0400 - xu-gillian: merge master

Fri Mar 18 16:33:37 2022 -0400 - xu-gillian: characters spaces and paragraphs

Fri Mar 18 16:19:03 2022 -0400 - Kevin Li: maximize/minimize button responds properly to maximized property

Fri Mar 18 16:18:19 2022 -0400 - Kevin Li: window size, position, maximize saved by config file

Fri Mar 18 15:03:28 2022 -0400 - Kelly Jia: Calling hilite.me is working! The code string is getting properly encoded now

Fri Mar 18 18:49:23 2022 +0000 - Kevin Li: Merge branch '69-bug-windows-aerosnap-crashes-other-os-s' into 'master'

Fri Mar 18 18:40:01 2022 +0000 - Cotapher Xie: Merge branch '24-file-exporting' into 'master'

Wed Mar 16 15:00:35 2022 -0400 - Kevin Li: added OS check for snap enable

Wed Mar 16 12:24:43 2022 -0400 - Cotapher: Added export note function with user specified dir

Wed Mar 16 11:47:36 2022 -0400 - Cotapher: added itext jars and dependencies for pdf export

Tue Mar 15 22:26:27 2022 +0000 - Kevin Li: Merge branch 'hotfix-saveonclose' into 'master'

Tue Mar 15 18:24:19 2022 -0400 - k348li: created StageUtils for save on close confirmation

Tue Mar 15 17:01:44 2022 -0400 - Kelly Jia: Trying to call the hilite api, but its not returning corectly :(

Tue Mar 15 12:33:58 2022 -0400 - Kelly Jia: Add the CustomHTMLEditor with a new button for code blocks

</details>