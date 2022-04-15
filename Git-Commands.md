**Some useful commands to use GIT**

**Git Command Line to run in command prompt**<br/>
echo "myYogaMate" >> README.md <br/>
git init<br/>
git add README.md<br/>
git branch -M main<br/>
git remote add origin git@github.com:SunitaAcharya/myYogaMate.git<br/>
cat filename<br/>
git checkout master<br/>
git branch<br/>
**To add new file from local system to Git**<br/>
vim filename<br/>
git add filename<br/>
git commit -m "commit comment"<br/>
git push -u origin main<br/>
git push --set-upstream origin master<br/>
**To pull code from git to local system**<br/>
git pull<br/>

**For Submodule**<br/>
cd myYogaMate/<br/>
git submodule update --init --recursive --remote<br/>
cd InferenceHelper/<br/>
sh third_party/download_prebuilt_libraries.sh<br/>

**For help**<br/>
git --help <br/>
