# Overview

A pull request contains a small patch: a portion of source code (fix or addition) that can be directly applied to the main ODAMEX source code.

# Benefits

There are some benefits for yourself and others to be gained from submitting a patch:

* ODAMEX can be made more enjoyable to play and have its stability and robustness improved.
* If you're a new developer, it can improve your programming language skills.
* If you're an advanced developer, it can improve your knowledge of the DOOM source code.
* If you submit several patches, you will be included on the credits/contributors list (and eventually gain developer [[GitHub]] write access)
* If you submit big patches such as those that fix major crashes or add a feature that betters Odamex, you will be granted [[GitHub]] write access.

# Guidelines for patches

Be sure you have the latest [[GitHub]] revision to ensure that you aren't fixing something that has already been fixed. Patches must comply with the [coding standard](https://odamex.net/wiki/Coding_standard)

# Sending us a pull request (PR)

For a detailed description of GitHub's pull request process, view their [detailed article here](https://docs.github.com/articles/using-pull-requests). To submit a PR to Odamex, a simple workflow includes the following:

1. First things first, make sure you're not fixing something that hasn't already been fixed. Search on the [bug tracker](https://github.com/odamex/odamex/issues) for anything similar to what you're addressing.
2. You'll need to [create a GitHub account](https://github.com/signup) if you haven't already done so. This isn't an Odamex account. With a GitHub account, you can create bug or suggestion reports, start discussions, make posts, improve Wiki articles, and contribute to all other projects on GitHub besides Odamex.
3. [Create a fork of Odamex](https://github.com/odamex/odamex/fork) to your GitHub account.
4. You'll need to clone your own Odamex fork (or repository/repo). See [[Compiling Odamex]] for details.
   * NOTE: You won't be cloning the main Odamex repo at [https://github.com/odamex/odamex](https://github.com/odamex/odamex). The format will be <u>https:\//github.com/&lt;your username&gt;/odamex</u>.
5. Use either your preferred [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) or favorite text editor to edit the files you're seeking to patch. See [[Hacker's Guide]] for details on Odamex's file structure and naming scheme.
6. Finishing up by [[compiling Odamex]] to make sure your revision doesn't break Odamex's build process or fail to compile.
7. Run your new build to test the functionality of your patch.
8. Once you've verified the build process and functionality of your patch, you'll need to submit your patch to your own repo. Your Git workflow is the following:
   1. "Commit" your changes to your local repo.
      * NOTE: When asked to create a "Message" for your new commit, make your comment short and brief (ideally one sentence) while describing what you changed and what it fixes, and only use [simple past tense](https://www.grammarly.com/blog/verb-tenses/). For example, don't say:
        * `"I changed the netdemo recording file. This is because net demos weren't properly recording player colors. This is now fixed."`
      * Or:
        * `Fixed bug I forgor`
      * Do this instead:
        * `Add write line to d_net.cpp to address netdemos not saving player color.`
   2. "Push" your changes to your online fork.
9. Now that your patch is available to the world wide web on your online fork, you can submit it to the main Odamex repo for potential inclusion.
   1. Create a [**new pull request**](https://github.com/odamex/odamex/compare).
   2. Click the blue **<u>compare across forks</u>** link.
   3. In the right-hand "**head repository:**" drop down menu, select your fork and branch.
   4. Click the blue "**Create pull request**" button.
   5. Make sure to add an appropriate title and detailed description before finalizing your PR with "**Create pull request**".

# External Links

* [diff utility](http://en.wikipedia.org/wiki/Diff)
* [patch utility](http://en.wikipedia.org/wiki/Patch_%28Unix%29)