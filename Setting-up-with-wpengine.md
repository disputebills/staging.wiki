[Generate new ssh key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

```bash
ssh-keygen -t rsa -b 4096 -C "willis.bryan@live.com"

Ensure ssh-agent is enabled
```bash
eval "$(ssh-agent -s)"
```
Add key to agent
```bash
ssh-add ~/.ssh/id_rsa
```

Copy your key to clipboard
```bash
pbcopy < ~/.ssh/id_rsa.pub
```

Paste ssh key to to [Github](https://github.com/settings/keys) and [wpengine](https://my.wpengine.com/installs/disputebils16/git_push)

Wait about 10 minutes and then check to see if it worked
```bash
ssh git@git.wpengine.com info
```

Once you are connected to both you can add the repo. One thing you could do is use sparkleshare to auto sync with github and then  

If it's local you can add it like this
```bash
cd ~/path/to/my-repo
git remote add staging git@git.wpengine.com:staging/d.git
git remote set-url --add origin ssh://git@bitbucket.org/user/myproject.git
```

git push staging master

git@git.wpengine.com:staging/disputebils16.git

