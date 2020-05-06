Intro Goes Here...

# Set Up SSH Keys So You Don't Have to Always Log In When Accessing a Remote Machine

Using SSH keys you can make it so each time you want to 'ssh' to or 'scp' to/from a remote machine you don't have log in again.  In essence it creates a cryptographic key that the two machine use to authenticate each other.
Here is how:

On the remote machine:
* ``cd ~``
* ``mkdir .ssh``

From your own machine:
* ``ssh-keygen -t rsa -b 4096``
You can leave all the prompted fields blank.  This will create a public (``id_rsa.pub``) and private (``id_rsa``) key.  The public key can be shared with remote machines, Github, etc (as we will do next), but the private key should remain secret.  With the private key, someone could log in as you.

If file .ssh/authorized_keys does not exist on the remote machine (the common case), just copy the generated key you just generated to the remote machine: 
* ``scp ~/.ssh/id_rsa.pub username@remoteMachine.edu:~/.ssh/authorized_keys``

If authorized_keys does exist on the remote machine you will just want to append your new key to that file: 
* ``cat ~/.ssh/id_rsa.pub | ssh username@remoteMachine.edu "cat - >> ~/.ssh/authorized_keys"``

Now you can copy things over to a remote machine without specifying a password, as in:
* ``scp someFileOnMyMachine someuser@remoteMachine.edu:targetLocation``

or

* ``scp someuser@remoteMachine.edu:someRemoteFile targetLocationOnMyPC``

And, if you have the same username on both the local and remote machines, then you don't even need to specify
the ``someuser@`` part in the above commands (it will just fill it in for you).

Using the above you can also easily log into the remote machine as in ``ssh remoteMachine.edu``.  Once you log in to the remote machine, you can always close the connection with ``^D`` (control-D).

## Using SSH Keys with Github 

When you clone a Github.com repository, instead of using the https:// link, use the clone command with a URL in this format:

  git clone git@github.com:byuccl/<repo_name>.git 

If it helps, on Github.com, when you click the green Clone button, a hyperlink will appear titled "Use SSH".  Click this, and the repo URL will change to the format above (see image below).

[[images/git_checkout_ssh.png]]

If you already have a repo clones, you can change the URL used using this command:

  git remote set-url origin git@github.com:byuccl/<repo_name>.git 

In order to have the git repo work with a SSH remote, you need to register your public key with Github.com.  On Github, go to your **Account Settings** (__This is not the repo settings.  Your SSH key is associated with your account, not with an individual repo__).

In your settings you should see a **SSH and GPG keys** section.  In that section there is a "New SSH key" button, where you can paste in the text from your ''id_rsa.pub'' public key.  

Once you have that saved, you should be able to clone any repo on Github that you have access to, without requiring you to ever enter your username and password.

--------------------------
Initially created by Brent Nelson, May 2020.