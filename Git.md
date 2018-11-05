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



## Git Workflows

### 1. Centralized Workflow

Everyone has push access to the central repo.

Git makes sure that no one overwrites others code.

![screen shot 2018-11-05 at 5 30 43 pm](https://user-images.githubusercontent.com/11595602/47997294-51f54900-e121-11e8-8125-af219af79b06.png)



### 2. Integration-Manager Workflow

Every developer forks the upstream.

Sends his/her feature to his public clone.

From the public clone, a Pr is sent to official repo.

![screen shot 2018-11-05 at 5 32 38 pm](https://user-images.githubusercontent.com/11595602/47997341-7ea96080-e121-11e8-8639-a5ff7823b0ef.png)


### 3. Dictator and Lieutenants Workflow


1. Regular developers work on their topic branch and rebase their work on top of master. The
master branch is that of the reference repository to which the dictator pushes.
2. Lieutenants merge the developers' topic branches into their master branch.
3. The dictator merges the lieutenants' master branches into the dictator’s master branch.
4. Finally, the dictator pushes that master branch to the reference repository so the other
developers can rebase on it.

![screen shot 2018-11-05 at 5 33 32 pm](https://user-images.githubusercontent.com/11595602/47997367-9680e480-e121-11e8-9968-648a61bc6c10.png)


