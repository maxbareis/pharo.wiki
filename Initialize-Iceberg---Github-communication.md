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
3. Clone again repository<br>
Your repository is probably outdated as the images have been created with probable older versions. Therefore you need to get the repositories in sync by cloning again from github.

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

You can find more details about Git-Terminology (Push/Pull/Fetch/Clone etc) in the [Glossary](https://github.com/pharo-vcs/iceberg/wiki/Iceberg-glossary).
