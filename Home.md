Table of contents:

 * [[Contributing]] 
 * [[Extending HuBoard|Local Development]] 
 * [[Deploying HuBoard|Deploying]] 
 * API
   * [[Working with webhooks|Events]]
   * [[Conventions & Embedding Data|Conventions]]

## Creating a HuBoard

  * [[How do I create a new board from my GitHub repository?|Make board#creating-board]]
  * [[What happens when I create a project?|Make board#creating-board]]
  * [[How can I link multiple repositories to a board?|Make board#creating-board]]
  * [[How can I invite collaborators/team members to my HuBoard?|Make board#creating-board]]
  * [[How do I manage permissions for my Board?|Make board#creating-board]]

## General Support
  
  * [[Does HuBoard need read and write access to my repositories?|Home#support]]
  * [[How can I request a new feature to be added to HuBoard?|Home#support]]
  * [[How can I submit a bug report?|Home#support]]
  * [[Can I delete/remove my project from HuBoard?|Home#support]]


#### <a name="creating-board" href="Home#creating-board"></a> Creating a HuBoard

***

##### How do I create a new board from my GitHub repository?
Creating a new board is simple. Log into HuBoard, select your repository then follow the options for configuring your labels and you're done!

##### What happens when I create a project?
With HuBoard, project creation centers around GitHub, HuBoard just takes project data makes a Kanban board.

##### How can I link multiple repositories to a board?
Linking multiple repositories is straight forward and for your convenience we have a short 30 sec video that demonstrates how to link repositories [here.](https://ilos.video/rGQDCv) 

##### How can I invite collaborators/team members to my HuBoard?
HuBoard's data is GitHubs data. So your HuBoard will have the same collaborators/team members that you have on GitHub.

##### How do I manage permissions for my Board?
HuBoard matches GitHub’s permissions. 
i.e. A collaborator granted read only access to your repository in GitHub will only be able to view cards on HuBoard, drag and drop, and editing features will be disabled.



#### <a name="support" href="Home#support"></a> General Support

***

##### Does HuBoard need read and write access for my repositories?
Yes, in order to move cards and write to them, along with creating columns HuBoard requires both read and write access. We also ask for email permissions to assist us in supporting you.

For more information on GitHub OAuth Scopes visit this [link.](https://developer.github.com/v3/oauth/#scopes)

## Guide to customizing your HuBoard

  1. [[Customizing column titles|Home#labels-explained]]
  1. [[Customizing column order|Home#labels-explained]]
  1. [[Configuring work in progress limits|Home#labels-explained]]
  2. [[Linking repositories together|Home#linking-repositories]]



#### <a name="labels-explained" href="Home#labels-explained">#</a> Customizing columns with GitHub labels 

***

##### General overview
HuBoard relies on specially formatted labels in your project to work. HuBoard labels use the following pattern.

>  # - Title <= 3

Where:

>  '#' == index of column

> 'Title' == column header

> '<= 3' == Work in progress limit

HuBoard's default agile configuration:

>  0 - Backlog

>  1 - Ready <= 5

>  2 - Working <= 3

>  3 - Done

##### Changing the order of columns

HuBoard uses the first part of the label to order the columns of your board. It tries to be as forgiving as possible when it orders your labels. An example use case is that you want to add an extra column to your HuBoard called design. You would simply add a label called `3 - Design` and rename the Done label from `3 - Done` to `4 - Done`

##### Changing the name of the column

HuBoard uses what ever you put in the middle of the label as the column title. If you ever want to change the title of a column in HuBoard simply rename the label but be careful not to affect the order or the WIP limit.

##### Adding a WIP limit to your HuBoard.
Limited WIP (work in progress) is one of the [six core practices](http://en.wikipedia.org/wiki/Kanban_(development)#Six_core_practices) of Kanban. Heres what it looks like if in HuBoard     
    
![wip limit](http://f.cl.ly/items/1S1M031Y3R1G252M0c1O/Screen%20Shot%202014-02-06%20at%205.02.03%20PM.png)

You can easily add a WIP limit to any column by adding `<= #` at end of your column label. It's an attempt to make it as english as possible. So a label like `2 - Working <= 4` reads, the second column on the board, titled working, allows less than or equal to 4 issues of limited work in progress.

#### <a name="linking-repositories" href="Home#linking-repositories">#</a> How to link repositories together

***

Add labels to your repository with the following pattern

>  Link <=> username/repo

Example:

> Link <=> rauhryan/ghee

Reciprocal links must be present in any two repositories that are to
be linked together.

For help distiguishing cards add a custom color to label and huboard
will add a border to issues belonging to the linked board

Note:
    linked boards will aggregate milestone and label together.
Milestones are aggregated by the title and **must** be exactly the
same in order to work. Labels are aggregated by the label's name the
labels **name and color** must match in order to work.
