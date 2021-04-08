Welcome to the Understanding-the-GitHub-Flow wiki!

# 1. Create a branch
![branch](https://media-blog.sashido.io/content/images/2018/02/branch.gif)

Branches make a lot of sense if you're a developer and working on different features or ideas in progress at any given time. Some projects might offer a lot of flexibility in how users manage changes. This however might cause some difficulties in order to finish a project. In those cases, branching is a great method to manage this workflow.
You can use branches to safely experiment with changes to your project. Branches isolate your development work from other branch changes. For example, you could use a branch to develop a new feature or fix a bug without affecting the master branch until it's ready to be use if decided to be.

### ProTip
Branching is the main concept in Git, and the entire GitHub Flow is based upon it. Most important is that anything in the master branch is always deployable.Git makes no technical distinction between the master branch and feature branches, so developers can edit, stage, and commit changes to a feature branch but branch name should be descriptive (e.g., refactor-authentication, user-content-cache-key, make-retina-avatars), so that others can see what is being worked on.


# 2. Add commits
![commit](https://media-blog.sashido.io/content/images/2018/02/commit.png)

You cannot start making any changes without creating branch. Once you create a branch you can add, edit or delete a file, you are making a commit so your progress is being visible while you work on a feature branch.
Sometimes, you'll need to explain why you're doing things in a certain order. Each commit in the repository's history contains information of your work that others can follow your progress and description explaining why a particular change was made for better understanding rather than added to the project after all the work has been completed. 
A good feature is that each commit considers a separate unit of change this way you can go back and do changes if a bug is found, or if you decide to head in a different direction.


### ProTip
If you focus on clear commit messages people will get better understanding on your work and follow along to provide a feedback.

# 3. Open a Pull Request

![pr-tab](https://media-blog.sashido.io/content/images/2018/02/pr-tab.gif)

Pull Requests role is to initiate discussion about your commits. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.
You can open a Pull Request at any point during the development process. Basically, you don’t need a code to open a Pull Request just at least an idea what’s going to be about. You might need an advice or help on some idea. If you are using [GitHub](https://github.com)'s @mention system you can even ask for a feedback from specific people or teams which makes it easier to get the right help.




### ProTip

Many development teams use pull requests as a way to control and socialize the code changes made for a given project. If you're using a Fork & Pull Model, Pull Requests always notify project maintainers about the changes you'd like them to consider. If you're using a Shared Repository Model, Pull Requests help start code review and if there are any changes needed before they're merged into the master branch.

# 4. Discuss and review your code

![merge-button](https://media-blog.sashido.io/content/images/2018/02/merge-button.png)

Most of the times once a Pull Request has been opened leads to discussions about your changes and opens more questions for good or bad but the idea is to resolve and clear off all of the queries. In this case Pull Requests are taking place to encourage and capture this type of conversation.
If you continue pushing on feedbacks about your commits it might turns helpful if someone comments that you forgot to do something or if there is a bug in the code, you can fix it in your branch and push up the change. GitHub will show your new commits and any other feedbacks you may receive in the unified Pull Request view.


### ProTip
Having the right guidance at the right time is critical to success. Use Markdown to add rich formatting, tables, and images to your project pages, README files, dashboards, and pull request comments.

# 5. Deploy on SashiDo
If you have 2 apps with SashiDo one for production and another for development, you can easily manage the access and collaborate with your colleagues. For example, you can add your new developers of the team only to the development application as collaborators. This way nothing will go in production until it's verified. Then you can safely merge your code into the master branch.

### Useful stuff
- [Find the official short GitHub Getting Started series on YouTube](https://www.youtube.com/watch?v=47E-jcuQz5c&index=1&list=PLg7s6cbtAD17Gw5u8644bgKhgRLiJXdX4)
- [Getting Started with CloudCode on SashiDo](https://blog.sashido.io/tag/cloud-code/)
- [Getting Started with Website Hosting on SashiDo](https://blog.sashido.io/tag/web-hosting/)
- [Getting Started with WebHooks on SashiDo](https://blog.sashido.io/tag/webhooks/)