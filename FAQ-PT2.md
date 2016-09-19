##Creating a HuBoard

##### <a name="create" href="FAQ PT2#create"></a>How do I create a new board from my GitHub repository?

Detailed instructions [here](https://github.com/huboard/huboard/wiki/Customizing-HuBoard#create-your-board)

##### <a name="link" href="FAQ PT2#link"></a>How can I link multiple repositories to a board?
Linking multiple repositories is straight forward and for your convenience we have a short video that demonstrates how to link [in app](https://ilos.video/SWHDqN) OR using our [conventions](https://github.com/huboard/huboard/wiki/Customizing-HuBoard#linking-repositories-together)

##### <a name="invite" href="FAQ PT2#invite"></a>How can I invite collaborators/team members to my HuBoard?
HuBoard's data is GitHubs data. So your HuBoard will have the same collaborators/team members that you have on GitHub.

##### <a name="permission" href="FAQ PT2#permission"></a>How do I manage permissions for my Board?
HuBoard matches GitHub’s permissions. 
i.e. A collaborator granted read only access to your repository in GitHub will only be able to view cards on HuBoard, drag and drop, and editing features will be disabled.

## General Support

##### <a name="read-write"></a>Why does HuBoard need read and write access for my repositories?
GitHub requires that we request full read/write access to a repository in order to manipulate cards (issues) and to manage columns (labels). See [GitHub OAuth scope documentation](https://developer.github.com/v3/oauth/#scopes) for more information.

* We promise to only use these permissions to support user-requested actions.
* We only access repository contents to scan for [issue templates](https://help.github.com/articles/creating-an-issue-template-for-your-repository/). (See [huboard-web#248](https://github.com/huboard/huboard-web/pull/248) for details).
* We never store authorization tokens beyond your current session.
* We also ask for email permissions to assist us in supporting you.

And because we're open source, you can verify all of this yourself!

##### <a name="feature"></a>How can I request a new feature be added to HuBoard?
The best way to add a feature request would be to:

1. Search [our board](https://huboard.com/huboard/huboard) to see if your issue is already an open card.
2. If it is, please comment in support of the feature!
3. If it's not, please open a new card describing your request.

##### <a name="bug"></a>How can I submit a bug report?
To submit a non-critical bug report, take the same approach as adding a feature request.

1. Search [our board](https://huboard.com/huboard/huboard) to see if your bug is already an open card.
2. If it is, please help us confirm and clarify the bug report!
3. If your specific bug has not been reported, please open a new card describing the issue and the expected behavior.

**NOTE:** If the bug is blocking or critical, please reach out to us directly so that we can address the issue as quickly as possible: support@huboard.com.

##### <a name="delete"></a>Can I delete/remove my project from HuBoard?
HuBoard does not have a database, so we do not store projects. If you would like to disable HuBoard's access to your GitHub repository, you can revoke our authorization in [personal settings](https://github.com/settings/applications). GitHub organization owners can also [deny access](https://help.github.com/articles/denying-access-to-a-previously-approved-application-for-your-organization/).

##### <a name="cards" href="General Support#cards"></a>Can I delete cards from my HuBoard?
Cards in HuBoard cannot be deleted, just like GitHub issues. Closed cards may be archived to remove them from boards.