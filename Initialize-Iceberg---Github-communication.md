## Summary
This page will explain the settings you need to make in Pharo to let Iceberg communicate with your Github repositories.

You need an account in Github for this to work.

## Setting credentials

You will need to set a valid set of credentials in your system to be able to access Github. In case you use SSH (the default way), you will need to make sure those keys are available. In case they are not (and you will notice as soon as you try to clone a project or commit a change into one), you can add them following this steps: 

- in linux, execute in your shell: 
```bash
    ssh-add ~/.ssh/id_rsa
```

- in OSX, execute in your shell: 
```bash
    ssh-add -K ~/.ssh/id_rsa
```

Both for OSX and linux you can add such lines in your `.bash_profile` (or the one corresponding to your shell installation) so they are automatically executed on each new shell session.

- in windows is more complicated, you may need to generate a pair of keys (that needs to be uploaded to your account on github). 
	- You can follow instructions on how to generate your keys [here](http://guides.beanstalkapp.com/version-control/git-on-windows.html#installing-ssh-keys).
	- Then you need to go to settings browser, search for "Use custom SSH keys" and complete your data there.
	- Alternatively, you can execute in your image playground:
```smalltalk
IceCredentialsProvider useCustomSsh: true.
IceCredentialsProvider sshCredentials
	publicKey: 'path\to\ssh\id_rsa.pub';
	privateKey: 'path\to\ssh\id_rsa'
```

> _Pro Tip:_: this can be used too in case you have a non default key file, you just need to replace "id_rsa" with your file name.

As soon as you have set your credentials in your system you need to tell Github that those credentials are allowed to access your repositories. You can find the ssh and GPG page in the settings section of your profile. See [Github Help](https://help.github.com/en/articles/connecting-to-github-with-ssh) for detailed instructions.

## Test connection
1. Create and open a new Image for example in PharoLauncher (see [Install Pharo](Pharo-Installation))
2. Open Iceberg
3. Click on Repair Repository<br>

![](figures/Iceberg-Repair-Pharo-Repository.png)

![](figures/Iceberg-Clone-Again.png)

![](figures/Iceberg-Clone-From-Github.png)

![](figures/Iceberg-Repair-Detached.png)

![](figures/Iceberg-Repair-Detached-Discard.png)

![](figures/Iceberg-Repair-Detached-Discard-Checkout.png)

### Repairing local repository missing

To solve this situation, you need to rebind your repository with a clone in disk.
You will be proposed with the repair menu item/button.
![](figures/2.repair.png)

And clicking on it will show you the repair view, showing an explanation of the current situation and some proposed solutions:

![](figures/3.repair-missing.png)

You can then choose to search in your disk for an existing clone or to clone a new repository.

![](figures/4.clone.png)

Once the repository has a clone, it will check the repository status and most probably you'll find out that your repository is in **Fetch required** state.

### Solving the Fetch Required

**Fetch Required** means that your image was built from a commit that cannot be found in your repository.
In other words, we need to update your repository, doing a fetch (more details of it in the [Glossary](Iceberg-glossary)).

![](figures/5.fetch-required.png)

If you click again on the repair action, you'll see that there are other repair actions available.
Usually, if you already have all your remotes correctly configured, doing a fetch will put you in a **Detached Working Copy** state.

![](figures/6.repair-fetch-required.png)

> _Pro Tip:_: Usually instead of doing a simple fetch (second option) it is quite powerful to create a branch (first option), give it a name like sync, bottom... This branch is pointing to the point where your repository and image are in sync and this is super useful to be able to checkout it later when you want to do multiple PRs on different and unrelated issues. This way you can go back to a sync state in one click and be super productive. 

