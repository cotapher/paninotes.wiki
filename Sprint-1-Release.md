This is our first sprint, which ran from Feb 7-18, 2022.

A big part of our first sprint is that our team pivoted from using Jetpack Compose to JavaFX. The first half of this sprint was widely used to experiment with the Jetpack Compose framework, but our team decided that JavaFX was better suited for our needs, especially with the JavafX HTML Editor component. Despite this, we still managed to complete numerous features for our app in JavaFX.

This sprint included the following functionality:

- Basic UI with menu bar, side panel, HtmlEditor pane, and window resizing
- The ability to create new notes as HTML files
- The ability to save notes inside notebook folders, with prompt to save changes before closing the program
- The ability to style notes as part of the HtmlEditor component
- Implementation of test framework using JUnit 5 and TestFX
- Partial implementation of text search within a note

<details>
<summary>97 commits during the sprint</summary>

Fri Feb 18 17:31:53 2022 +0000 - Cotapher Xie: Merge branch 'demo-prep' into 'master'

Fri Feb 18 12:30:31 2022 -0500 - Cotapher: clean up for demo

Fri Feb 18 12:07:54 2022 -0500 - Cotapher: added border

Fri Feb 18 11:52:30 2022 -0500 - Cotapher: added init dir for dialogs popup

Fri Feb 18 11:50:14 2022 -0500 - Cotapher: need to notify view to hide editor

Fri Feb 18 11:26:21 2022 -0500 - Cotapher: made a new file for fancy notes

Fri Feb 18 11:24:25 2022 -0500 - Cotapher: Added the note button trigger to open file

Fri Feb 18 11:17:30 2022 -0500 - Cotapher: added more fancy html file

Fri Feb 18 11:17:08 2022 -0500 - Cotapher: remove test notebooks

Fri Feb 18 10:49:52 2022 -0500 - Cotapher: Clean up test and fixed one test to remove file if exists

Fri Feb 18 05:06:43 2022 +0000 - Gillian Xu: Merge branch '16-search-highlight-function' into 'master'

Fri Feb 18 00:05:19 2022 -0500 - xu-gillian: the final highlighting

Fri Feb 18 04:04:28 2022 +0000 - Kelly Jia: Merge branch '43-create-new-note' into 'master'

Thu Feb 17 23:01:43 2022 -0500 - Kelly Jia: Merge branch 'master' into 43-create-new-note

Thu Feb 17 22:52:32 2022 -0500 - Kelly Jia: Add Note functionality

Thu Feb 17 22:10:30 2022 -0500 - Kelly Jia: Add Notebook button functionality, and starting tying in the low level files to Note/Notebook classes

Fri Feb 18 03:03:17 2022 +0000 - Cotapher Xie: Merge branch 'unit-tests' into 'master'

Thu Feb 17 22:01:23 2022 -0500 - Cotapher: finished business logic test for Model.kt

Fri Feb 18 02:07:02 2022 +0000 - Kevin Li: Merge branch 'hotfix' into 'master'

Thu Feb 17 21:05:19 2022 -0500 - Cotapher: added business logic tests

Thu Feb 17 21:04:19 2022 -0500 - k348li: hotfix

Fri Feb 18 01:16:55 2022 +0000 - Cotapher Xie: Merge branch 'unit-tests' into 'master'

Thu Feb 17 20:15:56 2022 -0500 - Cotapher: push test files

Thu Feb 17 20:03:12 2022 -0500 - Cotapher: Added menubar and menuitem ids, added ModelTest.kt, MainTest.kt

Fri Feb 18 00:40:20 2022 +0000 - Kelly Jia: Merge branch 'unit-tests-side-panes' into 'master'

Thu Feb 17 19:40:01 2022 -0500 - Kelly Jia: Merge branch 'master' into unit-tests-side-panes

Thu Feb 17 19:18:54 2022 -0500 - Kelly Jia: Finish tests for the side notebook pane

Thu Feb 17 18:26:20 2022 -0500 - Kelly Jia: Add tests for the icon pane and the notebook pane

Thu Feb 17 22:22:35 2022 +0000 - Cotapher Xie: Merge branch '48-integrate-notebooks-and-notes-with-file-system' into 'master'

Thu Feb 17 15:04:31 2022 -0500 - Kelly Jia: Merge branch '48-integrate-notebooks-and-notes-with-file-system' into 43-create-new-note

Thu Feb 17 15:03:35 2022 -0500 - Kelly Jia: Add the Add Notebook and Add Note buttons at the bottom of the notebook pane

Thu Feb 17 14:56:03 2022 -0500 - Cotapher: Added creating a html file

Thu Feb 17 12:25:19 2022 -0500 - Kelly Jia: Finish adding the button in the notebook pane to go back to the list of notebooks

Thu Feb 17 11:58:18 2022 -0500 - Kelly Jia: Start adding a button to go back to the list of notebooks in the side pane

Thu Feb 17 10:36:45 2022 -0500 - Cotapher: responsive menu bar

Wed Feb 16 23:06:36 2022 -0500 - Cotapher: add toggle for meta info button

Wed Feb 16 23:00:45 2022 -0500 - Cotapher: Make refreshable objects global in class

Wed Feb 16 22:49:25 2022 -0500 - Cotapher: add check to not display editor if file is null

Wed Feb 16 22:49:10 2022 -0500 - Cotapher: Have to make file nullable since it interacts with user

Wed Feb 16 22:06:49 2022 -0500 - Cotapher: add comments

Wed Feb 16 22:03:42 2022 -0500 - Cotapher: upgrade kotlin to 1.6

Wed Feb 16 22:03:15 2022 -0500 - Cotapher: Added button to show html metadata

Wed Feb 16 23:35:44 2022 +0000 - Cotapher Xie: Merge branch '21-save-on-close' into 'master'

Wed Feb 16 18:34:12 2022 -0500 - Cotapher: added custom confirmation dialog

Wed Feb 16 18:14:34 2022 -0500 - Cotapher: added close with saving and a confirmation dialog

Wed Feb 16 23:14:32 2022 +0000 - Kelly Jia: Merge branch '43-create-new-note' into 'master'

Wed Feb 16 17:59:25 2022 -0500 - Kelly Jia: Merge branch '43-create-new-note' of https://git.uwaterloo.ca/k348li/398-team-project into 43-create-new-note

Wed Feb 16 17:43:20 2022 -0500 - Kelly Jia: Fixing more conflicts

Wed Feb 16 17:55:16 2022 -0500 - Kelly Jia: Fix merge conflict

Wed Feb 16 17:43:20 2022 -0500 - Kelly Jia: More merge conflict fixing

Wed Feb 16 17:45:25 2022 -0500 - Kelly Jia: Merge conflict fixing

Wed Feb 16 17:51:46 2022 -0500 - Kelly Jia: MORE CONFLICTS??

Wed Feb 16 22:51:25 2022 +0000 - Kevin Li: Merge branch '45-setup-unit-test-framework' into 'master'

Wed Feb 16 22:51:25 2022 +0000 - Kevin Li: set up test framework with JUnit 5 and TestFX + sample test for menubar

Wed Feb 16 17:43:20 2022 -0500 - Kelly Jia: More merge conflict fixing

Wed Feb 16 17:45:25 2022 -0500 - Kelly Jia: Merge conflict fixing

Wed Feb 16 17:43:20 2022 -0500 - Kelly Jia: Added functionality for the side icon pane to open the side notebook pane

Wed Feb 16 22:28:50 2022 +0000 - Cotapher Xie: Merge branch '10-loading-a-note' into 'master'

Wed Feb 16 17:15:31 2022 -0500 - Cotapher: added new action for opening a file with file dialog

Wed Feb 16 20:22:37 2022 +0000 - Cotapher Xie: Merge branch '35-saving-a-note' into 'master'

Wed Feb 16 15:20:02 2022 -0500 - Cotapher: added control+s for saving

Wed Feb 16 15:16:01 2022 -0500 - Cotapher: added current file to Model.kt

Wed Feb 16 15:14:34 2022 -0500 - Cotapher: initialized editor first

Wed Feb 16 15:14:14 2022 -0500 - Cotapher: add html editor to TopMenuView.kt and add file save action

Wed Feb 16 15:04:50 2022 -0500 - Kelly Jia: Start adding the ui for the side icon pane

Wed Feb 16 19:55:50 2022 +0000 - Cotapher Xie: Merge branch 'fix_model_init' into 'master'

Wed Feb 16 14:55:08 2022 -0500 - Cotapher: fix init model

Wed Feb 16 19:51:00 2022 +0000 - Cotapher Xie: Merge branch 'add_mvc' into 'master'

Wed Feb 16 14:50:29 2022 -0500 - Cotapher: fix merge conflict

Wed Feb 16 19:45:58 2022 +0000 - Cotapher Xie: Merge branch 'master' into 'add_mvc'

Wed Feb 16 14:43:37 2022 -0500 - Cotapher: change proj name

Wed Feb 16 14:43:28 2022 -0500 - Cotapher: setup mvc

Wed Feb 16 18:00:25 2022 +0000 - Cotapher Xie: Merge branch 'refactor-kotlin' into 'master'

Wed Feb 16 12:46:14 2022 -0500 - Cotapher: abstracted away adding to menuList

Wed Feb 16 10:49:41 2022 -0500 - Cotapher: initialize on declaration

Wed Feb 16 10:38:30 2022 -0500 - Cotapher: remove !! and ?

Wed Feb 16 14:48:50 2022 +0000 - Kelly Jia: Merge branch '43-create-new-note' into 'master'

Tue Feb 15 22:39:12 2022 -0500 - Kelly Jia: Refactor the top menu out of the main method, and into its own file and class

Tue Feb 15 22:39:57 2022 +0000 - Kevin Li: Merge branch 'testJavafx' into 'master'

Tue Feb 15 17:34:49 2022 -0500 - k348li: cleanup - left menu bar in

Tue Feb 15 17:25:46 2022 -0500 - k348li: add htmleditor

Tue Feb 15 16:37:23 2022 -0500 - Cotapher: test new project

Tue Feb 15 14:45:50 2022 -0500 - Cotapher: rough passing data from javafx to compose and aurora

Tue Feb 15 11:17:49 2022 -0500 - Cotapher: Basic javafx compose interop

Mon Feb 14 21:47:07 2022 -0500 - Kelly Jia: Clean up - remove some unneeded imports and dependency

Mon Feb 14 21:44:56 2022 -0500 - Kelly Jia: Hook up the html to annotatedstring algorithm

Sun Feb 13 22:18:57 2022 -0500 - Kelly Jia: Now able to enter/delete text in the textfield area. Only stores raw text though (no styles currently)

Mon Feb 14 00:09:54 2022 +0000 - Cotapher Xie: Merge branch '4-menu-bar' into 'master'

Sun Feb 13 18:46:35 2022 -0500 - Kelly Jia: Create classes to store the note and the character styles

Fri Feb 11 15:44:51 2022 -0500 - Kevin Li: added menu bar

Fri Feb 11 15:22:55 2022 -0500 - Kevin Li: aurorawindow

Wed Feb 2 20:02:24 2022 +0000 - Kevin Li: Merge branch 'update-build-gradle' into 'master'

Mon Jan 31 16:18:17 2022 -0500 - k348li: update to the latest releases of kotlin and compose

Mon Jan 31 20:29:37 2022 +0000 - Cotapher Xie: Merge branch 'add-init-repo' into 'master'

Mon Jan 31 15:12:28 2022 -0500 - Cotapher: initialized a new repo #28

Mon Jan 31 15:11:58 2022 -0500 - Cotapher: add gitignore #28

Mon Jan 31 19:53:36 2022 +0000 - Cotapher Xie: Update README.md
</details>