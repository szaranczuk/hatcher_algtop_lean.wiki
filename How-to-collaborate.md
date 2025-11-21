# How to collaborate

1. **Install Git**  
   Installing Git on Linux should be straightforward.  
   The Windows version can be downloaded from [here](https://git-scm.com/install/windows).

   Git is a command line tool, and you use it via terminal. On windows, you can open terminal in some directory by clicking shift+right mouse button, and selecting "open powershell window here" option.

2. **Clone the Repository**  
   Clone this repository by typing

```bash 
git clone https://github.com/szaranczuk/hatcher_algtop_lean.git
```

This will create a directory named 'hatcher_algtop_lean', and download this repository there. You should now enter this directory by typing

```bash
cd hatcher_algtop_lean
```

3. **Create your own branch**  
 Branch is your independent workspace. Create it by typing 

```bash 
git checkout -b your_branch_name
```
If you want to switch between branches you have to type 
```bash 
git checkout branch_name
``` 
(without -b flag, as it creates new branch).

4. **Work**

Now you can start your work. Git allows you to save the current state of your project (make a commit) so you can revert to it later if needed (i.e. if you break something). In order to make a commit you have to specify which files you want to commit. You do this by typing
```bash 
git add filename
``` 
or simply 
```bash 
git add -A
``` 
to add all files. Then 
```bash 
git commit -m "commit message"
```


If you want to upload your project to remote repository (in order to show it to someone, or download it on other machine) you can type 
```bash
git push origin your_branch_name
```


To this point your work remains transparent to the main project. So you don't need to bother whether you break something if you do something.

5. **Merge your results with main project**


When you'll be ready to merge the output of your work to the main project you have to push your changes, and create a pull request via github website.  

When you enter "pull requests" section, you should see a big green button. In the next window you have to pick your branch, and the master branch, so that the arrow points from your branch to the master branch. You should also provide some description of your changes. You can ask someone to look at your changes, but it is not obligatory.  

If there are no conflicts you are free to merge your changes. If there are some, you have to resolve them. If you don't understand how it works, you should search for some information about it by yourself. Technically during this resolution you can break something in the main project, but your changes are completely revertible (what is true in general, unless you use --force flag in some command, which should be blocked), so no hard feelings.


