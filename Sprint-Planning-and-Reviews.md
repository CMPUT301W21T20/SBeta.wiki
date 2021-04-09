## This page is intended to keep notes of sprint planning and reviews.
### 02 March (D-17)
**Review**

1. Ask for feedback for project part 2 from our TA.
2. Get an idea of what is expected to be delivered in project part 3 (difference from part 4).
3. Discuss project part 3 requirements. Assign tasks for this week.
4. Talk about the possibility of pair programming.
5. Set up firestore. 

**Planning**

* Siyuan: Create the firestore database.
* Brian, Siyuan: path 1 in the [updated storyboard](https://github.com/CMPUT301W21T20/SBeta/blob/ec358dd8d0c9ae496a93ef64694d61bba3d7b835/doc/301%20stroyboard%20final%20version.png).
* Dayu, Hao: path 2 in the [updated storyboard](https://github.com/CMPUT301W21T20/SBeta/blob/ec358dd8d0c9ae496a93ef64694d61bba3d7b835/doc/301%20stroyboard%20final%20version.png).
* Xiang, Zihan: path 3 in the [updated storyboard](https://github.com/CMPUT301W21T20/SBeta/blob/ec358dd8d0c9ae496a93ef64694d61bba3d7b835/doc/301%20stroyboard%20final%20version.png).

### 09 March (D-10)
**Review**
1. Merge our individual work.

**Planning**
1. Added more paths in the [updated storyboard](https://github.com/CMPUT301W21T20/SBeta/blob/81f9a68e076e71538fd7a51b53458793310bdf6a/doc/301%20stroyboard%20final%20version.png) to be implemented.
2. Update the storyboard and UML design.
3. Create test cases.

### 16 March (D-3)
**Review**
1. Demoed our program to our TA. Was advised to [remove the username and passwords](https://github.com/CMPUT301W21T20/SBeta/issues/50) in the log-in process. This issue has been [resolved](https://github.com/CMPUT301W21T20/SBeta/pull/47).
2. Group reviewed our progress so far and made some adjustments in our design.

**Planning**
1. Priority be put into testing and documentation. Make sure what we have so far is bug-free.
2. Work on their individual part further.
3. To be discussed in next meeting: Refactor the User class.

### 23 March
**Review**
1. Demoed our program and other deliverables to our TA. Was advised to adding more unit testing method. But to do that, some implementations may require refactoring.
2. Given the mistake in our merging in the previous phase, we had a discussion about git workflows: work on your branch -> pull and merge main into your own branch -> deal with merge conflicts and do testing, make sure nothing breaks -> make a pull request

**Planning**
1. Make plans for the rest of the tasks to be implemented. Details can be found [here](https://github.com/CMPUT301W21T20/SBeta/blob/mid-pointcheck/doc/tasks.png).
2. Set more deadlines and meetings to merge our work together. 

### 30 March
**Review**
1. Demoed our program so far to our TA. 
2. Group reviewed our progress so far.

**Planning**
1. Everyone should try to finish and integrate their part by next week's meeting.

### 06 April
**Review**
1. We have "Minimum # of trials" when creating a new experiment. But we don't seem to be enforcing this minimum # of trials.
2. Still missing the details page for specific trials. i..e when I click on a specific trial, there should be a page of info about this trial.
3. In the Manual add a new trial page, the experiment name is always "LabDemo", no matter which experiment I choose. (Never mind it seems that it is the user name)
4. How are we using the "status" of experiments? Subscribe/unsubscribe, publish/unpublish, ending?
5. Display experiment, trial info
6. Partial matching?

**IN-MEETING**
1. How to enforce min number of trials? (Zihan > solved)
2. Display experiment name and type when adding a new trial. (Zihan > solved)
3. End experiment confused with sub/unsub experiment. (Siyuan > Solved)
4. Long-press to delete (to be deprecated), remove unpublished experiments. (Dayu)
5. Search to be modified to hide unpublished experiments. (Hao > Solved)
6. Trial info page (Zihan > Solved)
7. Experiment info on trials page. (Zihan > to be fixed)
8. Enable transition to trials page in search for experiments. (Hao > solved)
9. Remove "edit" from the hamburger button. (Zihan > solved)
10. Owned experiments added to the user in firebase upon adding a new experiment. (Dayu > solved)
11. My own experiment page to display owned/subscribed experiments. Modify list view adapter to distinguish owned/subscribed experiments. (Brian)
12. Ignore and statistics coordinating. Add "isIgnored" filed in the trial class. (Dayu, Zihan)
13. Results of trials over time (to be demoed) (Dayu > solved)
14. Add a time when adding a new trial (to be merged). (Dayu > solved)
https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=1688192#p4440046
https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=1713968#p4509606
15. (Optional) Enable scroll (in listview). (Hao > solved)
16. Search for user crashed if return no result (Brian > solved).
17. null location field for new trials to be coordinated. (Siyuan, Zihan > Solved) 
18. US 06.04.01 to be fixed (Siyuan)
19. QR code to be merged (Zihan)
20. QR code coordinate location (Siyuan, Zihan)
21. QR code consistent between run and between devices. (Xiang)
22. Document all your code if possible.
23. Test cases to be discussed next time.

**Planning**

Next meeting Wed 10 PM MDT.

### 07 April
**Review**
1. Note: "null" for trials w/o location.
2. Bug: Stores owner username and userID in experiments. However, the username can change and this field would not be updated. This would result in inconsistency in adding a new trial page and the detailed trial page. Use user ID to retrieve user name in the users collection. (Zihan)
3. Display region info on the experiment info page.
4. Remove unnecessary toasts. ("This one has date" Dayu)
5. Rearrange the main page. (make room for experiments).

**In-Meeting**

1. Separate "my own experiments" and "my subscribed experiment". (Brian)
2. Cannot add a trial if the experiment is ended (Zihan).
3. Can leave region blank when adding a new experiment. (Hao)
4. Plot to be fixed for two experiments type.(Dayu)
5. US 06.04.01 to be fixed (Siyuan).
6. Location to be fixed in generate QR code. and it needs to push to firebase.
7. Unit tests. (Trial related: Zihan, User: Siyuan, Experiment: Hao, Dayu)

**Planning**
Next Meeting: 8PM MST Thur 8, April

### 08 April
1. QRCode crash if no arg provided.
2. Lower case for Latlng in QR/Bar code.
3. Unit tests. (Trial related: Zihan, User: Siyuan)
4. Intent tests: trial activity (Xiang), search user (Zihan), replyQuestions (Hao)
5. Documentation (Siyuan)
6. Wiki (Siyuan)
7. Storyboard (Zihan), UML(Dayu)