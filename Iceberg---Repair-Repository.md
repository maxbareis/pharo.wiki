If you have a brand new image from a brand new pharo template you will need to repair the pharo repository in iceberg.

Open Iceberg (Tools->Iceberg or ctrl-o-i in windows)

![](figures/Iceberg-Repair-Pharo-Repository.png)

![](figures/Iceberg-Clone-Again.png)

For this test (and for all images with 'official' code) use the pharo-project/pharo.git from github. If you are fixing issues please keep in mind to use your fork (usually using your github name as owner name and pharo as project name).

![](figures/Iceberg-Clone-From-Github.png)

After cloning the repository still has a detached head (the 'changes' in your code are not in the repository). You solve this by repairing the repository again.

![](figures/Iceberg-Repair-Detached.png)

Now a window with new options appear. Choose Discard image changes and load repository version to bring your local repository up to date.

![](figures/Iceberg-Repair-Detached-Discard.png)

Finally you need to checkout and you will have an up to date local repository to start your work with.

![](figures/Iceberg-Repair-Detached-Discard-Checkout.png)

You can find more details about Iceberg-Terminology (Detached Head etc) in the [Glossary](https://github.com/pharo-vcs/iceberg/wiki/Iceberg-glossary).
