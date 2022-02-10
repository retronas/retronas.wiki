# Testing in RetroNAS

Testing in RetroNAS is a community effort, we cannot address every use case out there.

We are constantly looking at new options for functionality that can be add edto RetroNAS. When any new functionality is added we need to test it across as many use cases as possible.

## WARNING
We suggest you run this on a test instance of your hardware where possible, new functionality may prove problematic while it is being tested.

# Hardware
Our [[Supported hardware]] page lists the target hardware for the project but feedback on other alternate hardware will prove useful to improve the project. If you are running on alternate hardware one of the easiest ways to contribute is to test, test and test again, 

If you are looking to support the project, testing is one of the most valuable ways to help. 

# Reporting Results
Raising a [discussion](https://github.com/danmons/retronas/discussions) for new hardware/suggestions/new concepts or an [issue](https://github.com/danmons/retronas/issues) for problems with existing functionality on target hardware is the best way to get results logged against the project

# Requirements

## Existing functionality
There is nothing in particular you need to do to test existing functionality, see [[Installing RetroNAS]] and give it a go, if you run into problems please collection some basic information and include it in your report in the appropriate forum, see **Reporting Results**

## New functionality
when testing a new functionality you will need to be familiar some basic git usage to navigate between branches. The way git is laid out, the current project looks at a branch called 'main' we may with new functionality introduce it in an alternate branch until it is tested more thoroughly

To do this, as `root` change into the `/opt/retronas` directory (use `sudo` as applicable for your system)

```
# cd /opt/retronas
```
When RetroNAS installs it will `clone` a local (called `working`) copy of main RetroNAS branch to your system

To see the available branches in your local copy of RetroNAS 

```
# git branch -a
```

**Example result**
```
root@raspberrypi:/opt/retronas# git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/fix-mister-paths-alt
  remotes/origin/hdparm
  remotes/origin/main
  remotes/origin/ps3netserv-perm
root@raspberrypi:/opt/retronas# 
```

Branches should be named as per the functionality they add or issue they resolve, once you have identified the name of the branch you wish to test you can switch to that branch, the below example we will switch to the `hdparm` branch
```
# git checkout hdparm
```

**Example result**
```
root@raspberrypi:/opt/retronas# git checkout hdparm
Branch 'hdparm' set up to track remote branch 'hdparm' from 'origin'.
Switched to a new branch 'hdparm'
root@raspberrypi:/opt/retronas# 
```

From here you can test this functionality by running retronas as normal
```
$ sudo /opt/retronas/retronas.sh
```

Once you have completed testing, compile your results and advise the project see **Reporting Results**

When you are ready to can return to the main branch (or any other branch) by repeating the checkout process for the `main` branch

```
# git checkout main
```

```
root@raspberrypi:/opt/retronas# git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
root@raspberrypi:/opt/retronas# 

```

# Skipping git operations at launch
When you are developing new functionality it can be handy to skip the `git` operations that are coded into the launcher. This can be achieved by passing `-g` when running `retronas.sh`

```
# /opt/retronas/retronas.sh -g
```
