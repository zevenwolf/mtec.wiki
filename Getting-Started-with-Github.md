#Getting Started with Github

[Git Tutorial](https://try.github.io)

### Sign up on github.com

### Create your repository

Step 1

![New repository](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/newrepository.PNG)

Step 2

![Name your repository](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/repositoryname.PNG)

### [Download and Install Github for Windows/Mac](https://desktop.github.com/)

To upload code/images at home download github for Windows/Mac. When you download github for Win/Mac, it will ask you for your credentials. Make sure you install the command line tools.

### Clone your repository

Once you have created your repository on the github website, Open github for Windows/Mac. Click on the + and select the clone tab. Then click on the repository, github will ask you where to save the repository on your computer.

![Clone your repo](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/clone.PNG)

### Committing and Uploading files

To add files to github, you need to add them to the folder you cloned on to your computer. Once you have added them you need to first commit the files. If you have changes to commit it will notify you.

![If you have changes to commit it will notify you](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/main-screen.png)

When you click on the notification. You will be taken to another screen. 1. Type in a message associated with your commit. The more detailed your commit message is the easier it will be to decipher previous changes. Once you have written a message you 2. Click on the check mark to commit the changes. Finally you 3. Sync your repository. This will push files and code changes to github.

![Commiting and Pushing changes](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/commit.PNG)

## Adding files through github online

When you open your repository, the name of your repository will be followed by a / and a +. To add a file click on the +.

![Click on +](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/addfilev1.png)

When you click the + it will take you to the add new file GUI. This is useful to back up your arduino files or any notes you might want to write. Here you will:

1. Name your file
2. You can then paste in or write code or a note
3. Commit and push your code.

![add file GUI](https://github.com/zevenwolf/mtec/blob/master/commonfiles/using%20github/addfileui.png)


#Using github without GUI at School

1. First Clone your repository: git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY
2. Edit files
3. In terminal, cd or change directories into your cloned folder
4. Stage files by adding the changes: git add .
5. Commit changes: git commit -m "Add message here"
6. Push changes: git push origin master
7. Check github for changes

git should respond that it has uploaded all your files.


#Using github without GUI at Home

Note: This example is useful when running git on your own computer.

## How to create a local repository

mkdir directory or make a new folder. Open terminal in folder then type:

git init

### configure it with your name and email

git config user.name  "your name"

git config user.email "your@email.address"

### create a remote repository

curl -u 'your github user name' https://api.github.com/user/repos -d '{"name":"your repository name"}'

### link the two

git remote add origin url_to_your_repo_on_github

##Upload your code

### check your staged changes

git status

### add all

git add --all

### save them, make sure you remember your comment by using -m!

git commit -m 'my message'

### send to your remote repository

git push origin master

##If you have a repository

git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY

# If you notice that another users credentials are on the computer you are using

[See this help document](https://help.github.com/articles/updating-credentials-from-the-osx-keychain/#updating-your-credentials-via-keychain-access)
