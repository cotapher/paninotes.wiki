This is our second sprint, which ran from February 28 - March 11, 2022

This sprint included the following functionality: 
- Display notebooks and notes in the application. 
- Ability to have multiple notes open at the same time - Note Tabs
- Set up a local database. Notes can be saved both locally and backed up into database. 
- Added JMetro theming and icons can be used in dark theme. 
- Usage statistics (word count)

<details><summary>121 commits</summary>
Fri Mar 11 15:51:07 2022 -0500 - xu-gillian: spaces

Fri Mar 11 13:37:27 2022 -0500 - Kevin Li: fix imports

Fri Mar 11 18:16:03 2022 +0000 - Cotapher Xie: Merge branch 'server-testing' into 'master'

Fri Mar 11 13:03:45 2022 -0500 - Cotapher: note service tests work

Fri Mar 11 13:03:27 2022 -0500 - Cotapher: fix note service and change MutableIterable to MutableList

Fri Mar 11 12:47:18 2022 -0500 - xu-gillian: Merge branch 'master' into usage

Fri Mar 11 17:39:17 2022 +0000 - Cotapher Xie: Merge branch 'server-testing' into 'master'

Fri Mar 11 12:13:19 2022 -0500 - Cotapher: Fixed restore backup deserializing

Fri Mar 11 11:52:44 2022 -0500 - Cotapher: Refactor to service

Fri Mar 11 05:53:01 2022 +0000 - Kevin Li: Merge branch 'test-fix' into 'master'

Fri Mar 11 05:45:45 2022 +0000 - Gillian Xu: Merge branch 'usage' into 'master'

Fri Mar 11 00:45:23 2022 -0500 - k348li: missing argument

Fri Mar 11 00:41:28 2022 -0500 - xu-gillian: Merge branch 'master' into usage

Fri Mar 11 00:40:55 2022 -0500 - xu-gillian: jmetro theming

Fri Mar 11 05:34:41 2022 +0000 - Kelly Jia: Merge branch 'note-tabs-unit-tests' into 'master'

Fri Mar 11 00:31:01 2022 -0500 - xu-gillian: Merge branch 'master' into usage

Fri Mar 11 00:30:24 2022 -0500 - Kelly Jia: Merge branch 'master' into note-tabs-unit-tests

Fri Mar 11 00:30:15 2022 -0500 - xu-gillian: last edit removed for now

Fri Mar 11 05:28:40 2022 +0000 - Kevin Li: Merge branch '60-polish-up-the-theming' into 'master'

Fri Mar 11 00:26:46 2022 -0500 - Kelly Jia: Remove unneeded imports

Fri Mar 11 00:24:22 2022 -0500 - Kelly Jia: Test create notebook

Fri Mar 11 00:21:51 2022 -0500 - Kelly Jia: Fix after merging

Fri Mar 11 00:21:33 2022 -0500 - Kelly Jia: Merge branch 'master' into note-tabs-unit-tests

Fri Mar 11 00:20:27 2022 -0500 - Kelly Jia: In the model, test creating a note through the popup

Thu Mar 10 23:07:10 2022 -0500 - k348li: fixed a couple of icons

Thu Mar 10 23:00:30 2022 -0500 - k348li: Merge remote-tracking branch 'origin/master' into 60-polish-up-the-theming

Thu Mar 10 22:49:08 2022 -0500 - xu-gillian: Merge branch 'master' into usage

Thu Mar 10 22:48:04 2022 -0500 - xu-gillian: usage statistics popup

Fri Mar 11 03:45:39 2022 +0000 - Cotapher Xie: Merge branch 'restore_notes' into 'master'

Thu Mar 10 22:24:20 2022 -0500 - k348li: switch to ikonli font library (Material Design 2 set)

Thu Mar 10 21:56:36 2022 -0500 - Cotapher: restoring works if i delete the local file system

Thu Mar 10 21:03:56 2022 -0500 - k348li: created titlebar with fx-BorderlessScene

Thu Mar 10 18:26:10 2022 -0500 - k348li: all icons using MDL2 icons

Thu Mar 10 18:20:03 2022 -0500 - Kelly Jia: Add some delays into SideIconPaneViewTest to handle the animations, to make it pass

Thu Mar 10 18:13:45 2022 -0500 - Kelly Jia: Add 2 tests for the note tabs, to test the notebookAndName function and opening tabs

Thu Mar 10 16:58:46 2022 -0500 - k348li: jmetro theming for dialogs

Thu Mar 10 16:33:43 2022 -0500 - Kelly Jia: Lotsa fixes for backing up the notebook, and currently working on restore

Thu Mar 10 13:48:34 2022 -0500 - Kelly Jia: Testing some stuff with prism

Thu Mar 10 11:33:00 2022 -0500 - Cotapher: backup using only OneToMany on Notebook

Thu Mar 10 10:03:36 2022 -0500 - Cotapher: avoid infinite recursion

Thu Mar 10 10:00:58 2022 -0500 - Cotapher: add more columns to save in db to match object

Thu Mar 10 08:42:13 2022 -0500 - Cotapher: move http methods to model

Thu Mar 10 02:16:40 2022 -0500 - Cotapher: Added logic to distinguish between id and no id objects

Thu Mar 10 05:08:41 2022 +0000 - Kelly Jia: Merge branch '64-bug-error-when-you-try-to-create-a-new-note-when-you-have-no-notebooks' into 'master'

Thu Mar 10 05:08:31 2022 +0000 - Kelly Jia: Merge branch '50-add-tabs-to-have-multiple-notes-open' into 'master'

Thu Mar 10 00:03:17 2022 -0500 - Kelly Jia: When creating a new note, if there's no notebooks, show a warning popup instead

Wed Mar 9 23:46:18 2022 -0500 - Kelly Jia: Remove the unused NoteTab class, I created that for testing

Wed Mar 9 23:43:16 2022 -0500 - Kelly Jia: Merge branch 'master' into 50-add-tabs-to-have-multiple-notes-open

Wed Mar 9 23:42:38 2022 -0500 - Kelly Jia: Merge branch 'master' into 50-add-tabs-to-have-multiple-notes-open

Thu Mar 10 04:39:55 2022 +0000 - Cotapher Xie: Merge branch 'persist-notebooks' into 'master'

Wed Mar 9 23:30:22 2022 -0500 - Kelly Jia: Fix for when creating a note and choosing a notebook, the note wasn't being added to the notebook properly

Thu Mar 10 04:26:46 2022 +0000 - Kevin Li: Merge branch 'jmetro-theming' into 'master'

Wed Mar 9 23:21:53 2022 -0500 - Cotapher: Added backup notebooks and delete all backedup notes and notebooks

Wed Mar 9 23:20:52 2022 -0500 - Cotapher: Change note list to mutablelist

Wed Mar 9 23:17:42 2022 -0500 - Kelly Jia: Fix some errors caused by merge

Wed Mar 9 23:16:48 2022 -0500 - Kelly Jia: Merge branch 'master' into 50-add-tabs-to-have-multiple-notes-open

Wed Mar 9 22:26:48 2022 -0500 - Kelly Jia: Remove the Open option in the File menu

Wed Mar 9 22:17:17 2022 -0500 - Kelly Jia: When clicking the note buttons, make the corresponding tab selected

Wed Mar 9 22:12:01 2022 -0500 - Kelly Jia: When clicking the note buttons, make that tab selected/active

Wed Mar 9 21:49:43 2022 -0500 - Kelly Jia: Hide the tabpane when there are no open notes

Wed Mar 9 21:40:07 2022 -0500 - Kelly Jia: Some fixes to close tabs properly

Wed Mar 9 21:18:59 2022 -0500 - k348li: resolved merge conflicts

Wed Mar 9 21:07:28 2022 -0500 - k348li: cleanup

Thu Mar 10 01:43:12 2022 +0000 - Cotapher Xie: Merge branch 'load_note_from_json' into 'master'

Wed Mar 9 20:11:13 2022 -0500 - Kelly Jia: Try tying a tie to a note id

Wed Mar 9 19:22:06 2022 -0500 - Cotapher: Sending a test note from an HTML file works

Wed Mar 9 18:45:13 2022 -0500 - Cotapher: refactor note class

Wed Mar 9 12:35:12 2022 -0500 - Cotapher: jdbc is still needed for hibernate to work

Tue Mar 8 13:01:06 2022 -0500 - Cotapher: Rename to restore backup

Wed Mar 9 18:21:28 2022 -0500 - Kevin Li: dark theme switching

Wed Mar 9 16:42:08 2022 -0500 - Kevin Li: trying jmetro self build

Wed Mar 9 14:52:52 2022 -0500 - Kelly Jia: Merge branch 'master' into 50-add-tabs-to-have-multiple-notes-open

Wed Mar 9 19:35:12 2022 +0000 - Cotapher Xie: Merge branch '51-add-notebook-files-in-the-notebook-folders' into 'master'

Tue Mar 8 22:47:23 2022 -0500 - Kelly Jia: Start adding the tabs for each open note

Tue Mar 8 21:08:39 2022 -0500 - Kelly Jia: Some more small touchups

Tue Mar 8 21:06:52 2022 -0500 - Kelly Jia: Delete some old test files

Tue Mar 8 21:03:55 2022 -0500 - Kelly Jia: Some cleanup

Tue Mar 8 20:58:39 2022 -0500 - Kelly Jia: Remove files that are in .gitignore - build and .idea

Tue Mar 8 20:51:11 2022 -0500 - Kelly Jia: Merge branch 'master' into 51-add-notebook-files-in-the-notebook-folders

Tue Mar 8 20:48:26 2022 -0500 - Kelly Jia: Finish creating popup to choose notebook

Tue Mar 8 19:43:31 2022 -0500 - Kelly Jia: Add test directory with notes/notebooks for the SideNotebookPaneViewTest and delete .idea files that got committed

Tue Mar 8 19:16:48 2022 -0500 - Kelly Jia: Merge branch '51-add-notebook-files-in-the-notebook-folders' of git.uwaterloo.ca:k348li/398-team-project into 51-add-notebook-files-in-the-notebook-folders

Tue Mar 8 15:18:50 2022 -0500 - Kelly Jia: Adding the popup to let the user choose which notebook to save the note in

Tue Mar 8 19:00:44 2022 +0000 - Cotapher Xie: Merge branch 'Spring-server' into 'master'

Tue Mar 8 10:09:01 2022 -0500 - Cotapher: add note object with html

Tue Mar 8 10:08:26 2022 -0500 - Cotapher: reconfigured to use hibernate for schema and still load the data also remove jdbc dependency conflicts

Tue Mar 8 09:10:09 2022 -0500 - Cotapher: Sends note object back properly

Tue Mar 8 09:09:11 2022 -0500 - Cotapher: remove unused config

Tue Mar 8 08:48:29 2022 -0500 - Cotapher: add actuator

Tue Mar 8 08:45:44 2022 -0500 - Cotapher: Fix package naming and generate equals hashcode for JPA

Mon Mar 7 17:13:36 2022 -0500 - Cotapher: fixed auto loading schema.sql, data.sql

Mon Mar 7 16:46:51 2022 -0500 - Cotapher: update gitignore

Mon Mar 7 16:10:09 2022 -0500 - Kevin Li: merge master into branch

Mon Mar 7 20:40:37 2022 +0000 - Cotapher Xie: Merge branch 'Spring-server' into 'master'

Mon Mar 7 15:17:25 2022 -0500 - Cotapher: Move readme to root

Mon Mar 7 15:12:09 2022 -0500 - Cotapher: remove idea folder

Mon Mar 7 15:11:19 2022 -0500 - Cotapher: Add git ignore to root folder

Mon Mar 7 15:06:03 2022 -0500 - Kevin Li: color consistency

Mon Mar 7 14:43:08 2022 -0500 - Cotapher: basic http request working again

Mon Mar 7 14:01:40 2022 -0500 - Kelly Jia: Merge branch 'master' into 51-add-notebook-files-in-the-notebook-folders

Mon Mar 7 13:58:48 2022 -0500 - Kelly Jia: Remove the currentNotebook variable in Model, which still stored the current notebook filepath

Sun Mar 6 22:44:51 2022 -0500 - Kelly Jia: Add a test notebook directory for the SideNotebookPaneViewTest with hardcoded notebooks and notes, to make the unit tests all pass

Fri Mar 4 16:24:56 2022 -0500 - Cotapher: Create the schema.sql manually instead of hibernate

Fri Mar 4 15:49:20 2022 -0500 - Cotapher: remove modules

Fri Mar 4 20:45:00 2022 +0000 - Cotapher Xie: Merge branch 'Spring-server' into 'master'

Fri Mar 4 15:44:30 2022 -0500 - Cotapher: remove extra src folder

Fri Mar 4 20:39:18 2022 +0000 - Cotapher Xie: Merge branch 'Spring-server' into 'master'

Fri Mar 4 15:32:21 2022 -0500 - Cotapher: reset by copy files

Fri Mar 4 15:25:00 2022 -0500 - Kelly Jia: Small fix in ModelTest to test if the test notebook directory exists

Fri Mar 4 15:22:22 2022 -0500 - Kelly Jia: Add unit test in ModelTest to enter a notebook in the popup to create a notebook

Fri Mar 4 15:18:52 2022 -0500 - Cotapher: resolve merge conflict

Fri Mar 4 15:09:30 2022 -0500 - Cotapher: folder restructure

Fri Mar 4 14:39:38 2022 -0500 - Cotapher: reset server on file disk

Wed Mar 2 16:59:44 2022 -0500 - Kevin Li: animated notebook pane sliding in/out

Wed Mar 2 16:18:00 2022 -0500 - Kevin Li: some test css styling, also applied animated vbox to notebook pane

Wed Mar 2 13:33:22 2022 -0500 - Kelly Jia: Parse through the notebooks folder when the Model is initialized

Mon Feb 28 12:57:58 2022 -0500 - Cotapher: added controller and endpoint to retrieve notes from db

Mon Feb 28 11:57:41 2022 -0500 - Cotapher: added test note class and insert test data

Mon Feb 28 11:57:22 2022 -0500 - Cotapher: initialized a spring server with h2 db

Sun Feb 27 22:34:50 2022 -0500 - Kelly Jia: Remove the test notebooks I created

Sun Feb 27 22:34:26 2022 -0500 - Kelly Jia: Create new Notebooks directory (hardcoded for now), and don't prompt the user for where they wanna save the notebook

</details>