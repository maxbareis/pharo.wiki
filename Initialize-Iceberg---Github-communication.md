## Summary
This page will explain the settings you need to make in Pharo to let Iceberg communicate with your Github repositories.

You already have an account in Github.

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

