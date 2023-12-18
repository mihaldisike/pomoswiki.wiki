If you want to start working on servers, trust me it is not easy to get past people bothering you trying to login. On our first installation, we have over 20,000 password access request and fails - people just trying to hack into a new innocent server. 

Here is how to allow only SSH access. If you dont know what it is, then first read about it. 

After ensuring you can access via ssh
```
vi /etc/ssh/sshd_config
```
then change these lines
press the slash key / and add
```
PasswordAuthentication
```
this should take you to the next lines where the code that needs to be change is found
make sure they are the same as the code below - you can delete those and copy and paste
```
# To disable tunneled clear text passwords, change to no here!
PasswordAuthentication no
#PermitEmptyPasswords no

# Change to no to disable s/key passwords
ChallengeResponseAuthentication no
```

Need not tell you to save and quit :wq

after doing so restart ssh with

```
rcsshd restart
```

on your next login you won't see any nonsense. 

We learnt it free we give it free
