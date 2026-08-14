--> we learned about github in this week.

how to push code to github.


>Types of Branches.
3 types of branches.
-main.
-dev.
-feature.

>best pracrtices:

-make small comits.
-push code regularly.
-always use prs before merging.

>imp concepts.
git checkout -b feature/login  -->This creates the exact copy of our project. so we safly do 
                                  changes in it . if something went wrong our original code is still safe right.


-PROFESIONAL WAY TO USE GIT.

first create 3 branches . 

-main.          This is served to our final custommer.
-dev.           place where we push features where senior person reviews it.
-feature/login. we work in it. we create pr . if approve then merge it in dev.


-we first write code. then generates pr. pull request for seniors to check our code.
-we merge feature/login into dev. then main. 
-feature login creates the exact copy of our code which isnt pushed to our main repository yet.


>Git Feature branch: video 10th.

-git checkout -b fearure/signup.


>Merge Conflict resolution.

---conflict arrises when 2 diff people do changes in the same file and pushed it
   to the git-hub. 

->we created a conflict. then we resolved it ourself as well.
->first we created new file . pushed it to feature branch . then created the pull request.

->then we came back and did changes in another file and pushed it feature branch.
then the conflict was raised. 

->we get inside the dev branch and resolved the conflict and came back happily.




