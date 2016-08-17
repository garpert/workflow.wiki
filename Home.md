# workflow
This assignment will help in understanding how to use GitHub to collaborate with your team members. 

* [Common Git Commands](#common-git-commands)
  * [Making Commits](#making-commits)
  * [Branching](#branching)
* [Remote repositories](#remote-repositories)
* [Forking the repository](#forking-the-repository)
* [Collaborating with GitHub](#collaborating-with-github)
* [Assignment](#assignment)


## Common Git Commands

**Git** is the version control software we will be using to keep track of changes made to your web application. There are GUI interfaces available to work with git, but you will benefit greatly as a software developer by learning how to use command line tools to accomplish tasks. These are a few commands that will allow you to effectively use git to version control your project.  

### Making Commits
A "commit" is a record that creates a snapshot of your code, which is added to your repository's history. In order to create this snapshot, you must first *stage* the files you want to include in the snapshot. Once you have staged the files, you must physically create the snapshot within your project's history by making a *commit*.

- To see which files you've modified/added/deleted, and which changes are *staged* to be commited, use `git status`
- To view the changes you've made to each file use `git diff`
- `git add <file_name>` will add the file you specify to *staging*
- To stage all files you've changed, use `git add .`
- To create a new commit with all the files you have staged, type `git commit -m <message>`
- `git hist` will show you a history of all the commits you have added to your repository

### Branching 

Branching allows you to experiment with changes to your code base without impacting the working version. Your main branch is usually referred to as **master**. When you commit changes to a branch, they will not be reflected in other branches, unless you **merge** the changes. 

To see the branch you are currently working on, use `git status`.

- `git branch <branch_name>` creates a new branch
- To move to a different branch, use `git checkout <branch_name>`
- `git checkout -b <branch_name>` is a shortcut that creates a new branch, then switches to it
- `git merge <branch_name>` will merge changes from the branch you specify into the branch you are currently working on

## Remote repositories
**Remote repositories** refer to repositories stored in a different location. In our case, the remote repositories are stored on GitHub. 

You can add a remote repository to your local machine with the command 

```
git remote add <remote_name> <remote_uri>
```

`git remote` will provide you the names of remote versions of the repository that exist on your local machine. 

Once you've made changes to your code and commited the results, you may want to add those changes to your repository on GitHub. We can **push** the local changes to a remote repository with the command 

```
git push <remote_name> <branch_name>
```

Say your team members have made contributions to the codebase and have pushed those changes to GitHub. In order to get those changes on your local repository, you must **pull** changes from a remote repository using  

```
git pull <remote_name> <branch_name>
```

If you have used `git push origin master` or `git pull origin master`, this refers to pushing/pulling changes from a remote repository named *origin* into the *master* branch. 

## Forking the repository 

Each team must create changes to their own version of this repository. In order to accomplish this, it is necessary to **fork** the repository. **Forking** creates a copy of the repository on your GitHub account/organization that you can modify through your own commits. In order to accomplish this: 

![](tutorial_img/fork1.png)

1. Click the 'fork' button
2. Choose the location for your fork (this should be your team's organization)
3. Copy the repository onto your local machine, using `git clone <remote_repository_uri>`

![](tutorial_img/clone_fork_diagram.jpg)

## Collaborating with GitHub

The **scrum master** is responsible for enforcing the use of a workflow when contributing to a code base. This workflow will minimize the chances of making changes to the same lines of code, causing **merge conflicts**.

**Merge conflicts** result when 2 different branches have changed the same line number in a file. Learn more about how to fix merge conflicts [here](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/).

- For each task in a user story, you should create a feature branch with a name that describes what you are working on. 
- Commit your changes to this branch
- **Before pushing your branch to GitHub** make sure to update your code to reflect any changes made by team members using `git pull origin master`, which will pull changes from the *master* branch into your *feature* branch
- Push your branch to GitHub, which allows you to: 
    - make a pull request to merge the code into another branch
    - allow other team members to commit code to your branch

![](tutorial_img/push_branch.png)

- When you are done with a feature, create a pull request

![](tutorial_img/compare_PR.png)

The **master** branch should be used to describe the working/deployable version of your code. All completed features will be merged into your master branch. 

The **scrum master** ultimately merges the pull request into the master branch. All team members should be responsible for reviewing code in a pull request before it gets merged. If the code in a pull request needs to be modified before being merged, the pull request should be **closed**. A new pull request should be made to reflect changes made to the feature. 

![](tutorial_img/close_pr.png)

## Assignment
[This document](collaborating.pdf) provides details on Scrum fundamentals, as well as individual tasks for your team to complete.

You will be demonstrating your knowledge of GitHub workflow and Scrum fundamentals in this assignment. You will be making simple changes to the sample to-do app that was shown in discussions and lecture. The Scrum Master will assign these tickets/tasks to the team. **All** members of the team must complete 1 ticket/task. There may be more tasks than you have group members, in that case it is **fine** to not do a task. Just make sure that every team member does one task.

####Tasks/tickets
######Accomplish these tasks in whatever way you see fit. No limitatons.

1. Change the background color of the to-do app
2. Give the option to assign a priority to a to-do item  
 - For example: ["Now", "Tomorrow", "Someday"]
3. Add an "edit" button with appropiate functionality
4. Add a button to mark an item as "complete"    
 - this should signify that the item is complete somehow, but not delete it.   
 - You can do this by striking out the text or whatever other way you see fit.   
5. Show the total number of items in the to-do list at above the list.  
 - This number should change when items are added / deleted (duh).
6. A button to clear all "completed" tasks
7. Add functionality to enter todo item upon hitting the enter key, so you dont need to press the "add" button

#####In order to complete these tasks, you will need to:

1. Create a GitHub organization for your team. Fork this repository to that organization. 
2. You will not need to use Pivotal Tracker to track your tasks/user stories/tickets for this assignment.
2. Follow the timeline and tasks described [here](collaborating.pdf).
3. Make sure to follow the workflow. Create a new branch for each task, and make pull requests to merge changes into your code base. 
4. At the end, your forked version of this repo should have had 5/6 (or more) completed pull requests to merge branches for each feature update into the master branch.   
 - Your repo's master branch should have the updated code (in the todo-src directory) to reflect each task/ticket.

Have fun! :sunglasses: :+1:

#####Welcome to the workflow wiki!

CEN 3031 - Intro to Software Engineering
Fall 2015

>This semester you will be working in groups of 5-6 on a collaborative project using the Mean.JS
>software stack. To give your group a jump start, we want to break down the workflow that all of
>you will be expected to follow. While not everyone in the group will have a title, in a proper
>Scrum setup, no one single group member is more valuable than another. This document will
>help get your team on track. We’ll explain the basics of Scrum and Team dynamics, the basic
>workflow using Github, and a list of steps to getting set up.
>Scrum Fundamentals:
>Scrum Board & User Stories​
: ​
A scrum board is a way of organizing user stories with their associated
tasks, backlogged tasks, in-review code, and completed tasks.
As the customer communicates needs to the team and to the Product Owner, “User Stories” should
be written out for each feature. An example user story for a to-do app could be:
USER STORIES:
1. As someone who uses the app, I want to be able to add a task
2. As a customer, I want my to-dos to expire after a week
Using these stories, you will create a list of tasks for completing them. For the first one, an example of
a few task would be:
TASKS:
1.
2.
3.
4.
5.
Add an input box to the homepage – 1pt
Add a button to confirm adding item – 1pt
Add the function that appends the item to a database – 2pt
Tie the function to the input box – 1pt
Add unit test – 2pt
We were able to get 5 tasks out of one of the user stories in this example.
For the final piece, you need to assign point values to each task. If they’re simple task they get a small
amount of points. If it’s a harder task you’ll want to give it a much higher value. These points are used
to measure the team’s ​
VELOCITY. We use this number, to determine how many items can be
completed in a Sprint. If you set the sprints velocity to 20, your team is saying you’ll be able to
complete 20 points worth in tasks before the end of the sprint. Sprints are the time at which your
team works to get to a milestone. This semester you’ll have 4 sprints. In this course, we will be using
Pivotal Tracker ​
to manage our Scrum Board and keeping our teams on track.Team Fundamentals:
TEAM MEMBERS
The Scrum framework consist of three team roles: The Product Owner, the Scrum Master, and the
Team. As previously stated, everyone has equal value to the whole team. Below is a description of
each of the roles.
Product Owner:
This team member should be an outgoing people person, able to communicate to both
non-technical and technical individuals. As a Product Owner, it is your duty to meet regularly
with the customer and understand their needs. Taking those needs back to the team and
translating them into features your team should discuss what they can and cannot complete.
You should develop an empathic relationship with your customer because it’s your duty to set
the level of expectation and ensure they’re pleased each step of the way. The Product Owner
is in charge of setting a velocity, or speed, at which the team is able to maintain development
and complete features. Develop a relationship with the Scrum Master, this ensures the
product matches the customer’s vision.
Scrum Master:
This team member should be an organized individual who’s able to see the bigger picture in
terms of the customer’s needs and the team’s ability. The Scrum Master ensures that each
member of the team is completing their assigned task within the allotted time for the Sprint. If
tasks or features aren’t being completed, the Scrum Master is able to reassign a task to
another team member with the right skill set to complete the task. This person should keep
the Scrum board organized and understand which tasks need to be completed in order to
move on to the next. Finally, in order to keep the team in sync, he/she should have a solid
relationship with the Product Owner in order to keep the project in line with the customer’s
vision.
Team:
Arguably, the most important assets of the Scrum Team is the team itself. The team includes
every member of the Scrum Team including the Product Owner and the Scrum Master. Team
members assign themselves or get assigned by the Scrum Master different stories or task
from the Scrum Board. If a team member needs additional help on a task/feature, more than
one team member can be assigned to task. Pair programming is generally advised – two
develops to one user story.Team Meetings:
You are expected to meet with your group at least once a week outside of discussion and
class. Your team should plan to do live coding during these meetings. A suggestion is to pair
off and work on features together. These meetings are also a prime place to do merge pull
requests into the Master Branch of your project. Remember, the Scrum Master and the
developer who needs to merge should both perform a code review before merging into the
Master.
Team Workflow:
As previously stated, you will be using Pivotal Tracker as a scrum board. As soon as your group
has been assigned, you should create a Pivotal Tracker account and add all of your group
members.
The Team is in charge of adding user stories and creating task for those stories - add them to
the board. This is sometimes helpful to do with postit notes first, then move to Pivotal
Tracker.
The Scrum Master is in charge of delegating task, he should understand each team member's
strengths and weaknesses; assigning tasks that will help that member grow as a developer.
The Product Manager should continuously review user stories to ensure they’re in line with
the goals of the customer. If something doesn’t fit or ideas change, change the user story and
the associated tasks.
The Team members should pick up task and complete them within the Sprint timeframe. If an
item isn’t completed, the Scrum Master should move that to a backlog and review the item.
Occasionally, the original assigned developer is unable to complete the task. Be sure to use
the comment section on the task to update the status.
The Scrum Master should continue managing the Backlog - items here should be completed
ASAP unless there is a valid reason. (I.E.: A different task needs completed first)
In order to submit changes to the Master Branch of the Repo, the developer who added the
feature/task should sit down with the Scrum Master and code review. If there is a Merge
Conflict, handle it together.
The Product Manager should continue to meet/communicate with the customer, this will
allow for the project to grow and change from the original specifications. This help when
trying to meet expectations.
Finally, move the items to completed once the feature has been confirmed working and move
on to the task/item.
Team Setup:For Day to day communications use: GroupMe, Facebook Messenger, Slack, Google Hangouts,
Texting Messaging etc
For scheduling use: When2Meet, Doodle, Google Doc (WEEKLY MEETINGS)
Github Workflow:
Follow the tutorial in the README file.
✓ https://github.com/CEN3031/workflow
Practice Project:
Instructions located at the bottom of the Tutorial.
✓ https://github.com/CEN3031/workflow
To get your team familiar with Github and how the project will work here is a practice project that is
due for a grade. Each member of the group should contribute to this project.
9/9: ​
Project Assigned & Meet Group
9/15: ​
Project Due by 11:59pm
​
9/16: ​
Show Github and finished practice project to TA
TASKS
Accomplish these tasks in whatever way you see fit. No limitations.
1. Change the background color of the to-do app
2. Give the option to assign a priority to a to-do item
-- For example: ["Now", "Tomorrow", "Someday"]
3. Add an "edit" button with appropriate functionality
4. Add a button to mark an item as "complete"
-- this should signify that the item is complete somehow, but not delete it.
-- You can do this by striking out the text or whatever other way you see fit.
5. Show the total number of items in the to-do list at above the list.-- This number should change when items are added / deleted (duh).
6. A button to clear all "completed" tasks
Getting Started:
To get your team used to working with each other, we’ve put together a guide below to everything
that needs to be completed.
9/9:
Review Github Workflow in discussion & Agile Lecture in class
o
o
o
Be assigned the practice project.
Develop a communication network ​
BEFORE ​
leaving lab/class.
Day to day communications: GroupMe, Facebook Messenger, Slack, Google Hangouts,
Texting Messaging etc
9/11 by 11:59pm:
Group should decide on which projects they desire. Rank projects from 1 to 20. (1 is most
desired, 20 is least desired)
o
o
o
Choose Product Manager
✓ Create a Pivotal Tracker Board
✓ Get all of your availability hours for meetings and programming
▪ Options: When2Meet, Doodle, Google Doc
Choose Scrum Master
✓ Create Github Organization – Add all your team to it
▪ You will be using this Organization for the practice project assignment
and for your real project this semester.
✓ In the Organization’s Description – Name all of your team members and their
Github usernames
✓ Post the link to your Pivotal Tracker Board
Team:
✓ Join the Github Organization
✓ Join the Pivotal Tracker Board
9/14: ​
(GET THIS DONE AS SOON AS YOU KNOW YOUR PROJECT)
​
Product Manager: Contact your customer by email, set up a meeting for this week. 9/14 –
9/19. Your entire group should attempt to be at this meeting. ​
(SAVE ALL COMMUNICATIONS WITH CUSTOMER)
9/15:
Practice Project due
o
Each member of the group should have contributed and this should be clear via
Github9/21:
Sprint 1 Begins
o
Real Project Starts
