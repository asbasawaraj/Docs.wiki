* Before sending a PR always rebase  
```git pull --rebase upstream [Branch]```  
Then push to your fork to update the fork

* Midify recent commit with (Dont do this if you have alraedy pushed the commit to GitHub)  
```Git add .```  
```git commit -—amend```

or

```git commit --amend --no-edit``` - To not edit commit message

If already pushed to GitHub use

```git push -f origin some_branch```


* Unadd all staged files
```git reset```

* Git thinks about its data more like a
stream of snapshots. This makes Git more like a mini filesystem with some incredibly powerful tools built on
top of it, rather than simply a VCS. 

* Everything in Git is check-summed before it is stored and is then referred to by that checksum.The mechanism that Git uses for this checksumming is called a SHA-1 hash.

* Git comes with a tool called git config that lets you get and set configuration variables that control
all aspects of how Git looks and operates. 

* . /etc/gitconfig - Lowest priority - System wide
* . ~/.gitconfig or ~/.config/git/config - Mid priority - User wide
* .git/config - Highest Priority - Project wide

```$ git config --global user.name "John Doe" ```

```$ git config --global user.email johndoe@example.com ```

* To ignore all changes in foundation/www/ folder add below line to .gitignore file
`foundation/www/` - '/' at the end is important

* To ignore all files with name ".DS_Store" add below line to .gitignore file
`*.DS_Store*`

* git diff

![screen shot 2018-06-18 at 9 20 17 am](https://user-images.githubusercontent.com/11595602/41517497-f83bb4aa-72d8-11e8-9a91-19f23065ea12.png)

* Setup a feature branch on remote and push

```git push -u origin certification```


