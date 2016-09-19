##Create your board

### First visit

When you first visit any given repository with HuBoard, we offer to to setup the GitHub labels we require to organize your columns:

![create-board-prompt](https://cloud.githubusercontent.com/assets/1130665/17536574/282f6734-5e53-11e6-8e36-8e0c6f667281.png)

### Conventions

HuBoard relies on specially formatted labels in your project to work. HuBoard labels use the following pattern.

![label](https://cloud.githubusercontent.com/assets/1130665/17603585/1f00d602-5fcf-11e6-9841-599850d95b43.png)

Where:

>  `'2'` == index of column, use any number of columns that works best for your team

> `'Working'` == column header, this is also customizable - name your columns whatever you like!

> `'<= 5'` == Work in progress limit, omit this if you do not wish a WIP limit on your column

HuBoard's default agile configuration:

![column-labels](https://cloud.githubusercontent.com/assets/1130665/17603622/4fbafa34-5fcf-11e6-80db-ecb280b1a64c.png)

### Make your own board

You can skip the board creation process altogether and simply add your own labels to a GitHub repository.

![image](https://cloud.githubusercontent.com/assets/1130665/17604657/f88fa0ac-5fd3-11e6-877d-8b3ad99213f1.png)

Now when I visit https://huboard.com/discorick/repro-repo:

![image](https://cloud.githubusercontent.com/assets/1130665/17604700/2ecfdb14-5fd4-11e6-8bdd-6b1618b23224.png)

***

### Linking repositories together

Links can be created [in HuBoard](https://ilos.video/SWHDqN) OR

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
