Create new centralized repo
---------------------------
useradd -s /usr/bin/git-shell git
mkdir -p /srv/git
chown -R git.git /srv/git
#ensure this ownership is done.
usermod -G git kaloong

cd /srv/git


git init --bare --share=group mizuho.git
chown -R git.git /srv/git/mizuho.git

#Once the ownership of repo is set, the repo is now ready for cloning. 


Add new stuff to git
--------------------
cd mydata_folder
git init
git add .
git commit -m "First commit"
git remote add origin kaloong@repo.mihome.lab:/srv/git/xxx.git         <- ensure that xxx.git has been created on the centralised server.
git pull origin master
git push -u origin master


On client
---------
git clone kaloong@repo.mihome.lab:/srv/git/xxx.git mi
or
git clone git@repo.mihome.lab:/srv/git/xxx.git
