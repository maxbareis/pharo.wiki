## Step 3: Work on your image and push your change

Once you have modifications in your image, it's time to push those changes to your fork and make a pull request. To do that, we enforce the following process:

 - you create a local branch for the issue
 - you issue a pull request of that issue to the main pharo development branch

### Solving the Detached Working Copy

**Detached Working Copy** means that the image commit does not correspond with the repository commit (more details of it in the [Glossary](Iceberg-glossary)). At this point, we need to synchronize both to be able to work.

![](figures/7.detached-working-copy.png)

Most of the times, the easier thing to do in this case is to just create a new branch.
If you already know which issue you'll be working on, you can create a branch using the "New branch from issue" option.
Otherwise, a nice alternative is to create a temporary branch like **temp/synch** that you can later on remove.

![](figures/8.create-new-branch.png)