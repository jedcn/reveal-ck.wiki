# Publishing Slides

The slides created by reveal-ck are static html.

Thankfully, static html is easily published and shared via [Github Pages][github-pages].

## Github Pages and RevealCK

reveal-ck generates slides in the `slides/` directory.

This simple contract allows you to:

* zip up the contents of `slides/` and SFTP it to the server of your choice.
* rsync the contents underneath `slides/` to the web server of your choice.
* commit the content in `slides/` and then publish and share it via [Github Pages][github-pages].

### Step 0: Create some Slides

* Use reveal-ck as you normally would to create slides.
* Start tracking these slides in git
* Commit the result, create a repo for it, and push it up to http://github.com.
* Let's imagine that your slides landed here: https://github.com/jedcn/my-slides

### Step 1: Create a branch named `gh-pages`

Follow [these directions provided by github][github-pages-manual-create] for manually creating a `gh-pages` branch.

I usually start these directions with `cd /tmp`, meaning, I create a temporary clone on my local machine in the tmp directory. This lets me be sure that I won't impact my original slide presentation.

### Step 2: Clone the `gh-pages` branch to `./slides`

Once you've created a `gh-pages`, then return to the original location where you cloned and built out your slides. Then..

* Add `slides` to your `.gitignore`
* Eliminate the generated `./slides` directory with `rm -rf ./slides`
* Clone the newly created `gh-pages` directory into `./slides` by cloning a single branch, like so: `git clone https://github.com/jedcn/my-slides.git --branch gh-pages --single-branch ./slides`

### Step 3: Regenerate Slides, Commit, Push, Repeat

Now you've got the same repository cloned twice-- one version exists in the present working directory and a second, `gh-pages` version, exists underneath `./slides`.

To publish changes (and make future changes):

* Regenerate your slides with `reveal-ck generate`
* Change directory into `./slides`
* Look at what's in `index.html` with your browser
* Commit any changes and then push this branch back up to `gh-pages`, ala, `git push origin gh-pages:gh-pages`
* View what's at https://jedcn.github.io/my-slides, and circulate this.

You're done!

[github-pages]: https://pages.github.com
[github-pages-manual-create]: https://help.github.com/articles/creating-project-pages-manually/