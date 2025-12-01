# Walk-through on how to push a branch and then merge it to dev in github.
Replace any mention of test in the walk-through with correct input

***


## Making the commit.
Before the actual push there needs to be a commit made. First run "git add ." to make sure all new files (if there is any) will be tracked otherwise git will complain that there is untracked files when trying to commit.

<img width="636" height="53" alt="image" src="https://github.com/user-attachments/assets/5f807722-50cf-4c11-b2ca-cfc9b90923fc" />


***
Then run "git commit -m test". Replace test with messege text that explain what changes the commit contains and make sure it's in quotations marks. 

Example: **"Edit to menu logic"**

Just running git commit without "-m "test" " will take you into a menu where you have to insert a messege which can also to be done so this up to preference.

<img width="647" height="83" alt="image" src="https://github.com/user-attachments/assets/9d2269c8-95df-41c9-91e9-2e9e8db8bfda" />

***


Once the commit is done it needs to be pushed to github using "git push origin test" (test is the name of the branch being pushed to make sure the right one one written)

<img width="645" height="74" alt="image" src="https://github.com/user-attachments/assets/20a7b3de-b6b2-403a-b6a7-dc854053b452" />

***


## Pull request
Once our commit is push to our github project it's time to merge it with dev. We do this using pull request by clicking on new pull request.

<img width="1587" height="317" alt="image" src="https://github.com/user-attachments/assets/ed75cf1b-66b0-42a6-b839-426970bc2e66" />


***
In the pull request menu you create a new request by clicking the green button after selecting what dev you want to merge you branch to and which branch to merge. In the example image below the branch "feature-login" would be merge into the branch "dev"
<img width="1123" height="928" alt="image" src="https://github.com/user-attachments/assets/cc44a943-d8b1-43ca-9868-fb55c88fb32d" />


***


## Validating Pull Request
When your pull request is made you get moved to the page for the request. Before the request can go through at least one other team member need to confirm the changes and give a good to go.

<img width="956" height="927" alt="image" src="https://github.com/user-attachments/assets/dde61635-c1fa-40a3-930f-9837fb16b04e" />

***


To give the request the go ahead you need to go into Commits and then clicking on the commit listed. 

<img width="1290" height="320" alt="image" src="https://github.com/user-attachments/assets/95c54458-444d-41a6-b56c-76bb1ca803e0" />

***


Once you're in the selected commit you have to click the green button that says "review changes".

<img width="1879" height="507" alt="image" src="https://github.com/user-attachments/assets/89ab0b0d-517f-4d6e-8b8f-006362be6e67" />


***


When you click on review changes a menu will popup where you have to give a comment and then select what you wanna do which is to simply comment, approve the commit to go through or request a change to be made before it can be accepted.

<img width="742" height="589" alt="image" src="https://github.com/user-attachments/assets/9bc025b3-2e87-469e-bb4f-777c460013b8" />


***


If the pull request is accepted the changes are now merged into the dev branch and it's important that whenever it is done to inform the rest of the team so they can pull home the newest version of dev to avoid miss-matched version when merging later branches.