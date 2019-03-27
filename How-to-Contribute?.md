# Prerequisites

* You must be familiar with git. A basic knowledge of the commands: `push`, `pull`, `add`, `commit`, `branch`, `checkout` would suffice

* Familiarity with Jupyter Notebook

* Basic knowledge of python. Mind you, the extent of programming knowledge that you might require depends on the topic that you choose. In general, you will have to use `numpy` and `matplotlib`

* You might have to write mathematical equations, these are written in Latex. Therefore, you are expected to be familiar with the syntax.

* Knowledge of Markdown style writing and basic HTML might help you to represent your content better

## Style Guide<a name="styleguide"></a>
* Each branch will house only a single directory. All the files must reside inside it

* All your code for drwaing a figure would reside in a separate `.py` file.

* These `figure` files created then shall be imported into the jupyter notebook. You may choose to write a single function called `display()`  with necessary parameters to display the figure. This way the notebook will house only the important stuff. Peeps can have a peek at the code if they choose so...


## "Fork & Pull Request model" for code contribution

### The instructions in brief
1. Install Git.
2. Register at GitHub. Create your fork of NN-Notes repository https://github.com/rajubapi/NN-Notes (see https://help.github.com/articles/fork-a-repo for details).
3. Choose a task for yourself from the [TODO list](https://github.com/rajubapi/NN-Notes/wiki/TODO-list)
4. Choose a base branch for your work.The base branch here is "contributions".
5. Create a new branch (with a meaningful name) from the base branch you chose.
6. Add the content following our [Style Guide](#styleguide).
7. When you are done, push your branch to your GitHub fork; then create a pull request from your branch to the base branch (see https://help.github.com/articles/using-pull-requests for details).

## Making a good pull request
Following these guidelines will increase the likelihood of your pull request (PR) being accepted:
* Before pushing your PR to the repository, make sure that all the necessary content is present in the Jupyter Notebook and the illustrations are working fine.
* Add enough information, like a meaningful title, the reason why you made the commit and a link to the issue page if you opened one for this PR.
* Scope your PR to one topic/issue. Before submitting, make sure the diff contains no unrelated changes. If you want to cover more than one topic/issue, submit your changes for each as separate pull requests.
* Try not to include "oops" commits - ones that just fix an error in the previous commit. If you have those, then before submitting squash those fixes directly into the commits where they belong.
* Make sure to choose the right base branch and to follow the [Style Guide](#styleguide) for your code.

## Commit message format

* The commits must be in imperative mood. The best way to obtain it is like so:

Consider that you have made a commit which does the follows:

```bash
This commit will add the draw function
```

Your commit message will look like so:

```bash
Add the draw function
```

Just chuck the `This commit will` part.

* Capitalist the first letter of the commit

* Do not end the subject line with a period

## Final note

You can pick up any topic from the [TODO list](https://github.com/rajubapi/NN-Notes/wiki/TODO-list). You might consider dropping a message on the WhatsApp group, so that others know that you are working on it. 

**Do not forget to sign your commits.** [Refer this](https://pedrorijo.com/blog/git-gpg/)

These Guidelines are inspired by [OpenCV](https://github.com/opencv/opencv)
