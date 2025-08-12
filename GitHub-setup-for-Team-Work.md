# Getting Started to Work in Teams

## 1. Choose a Team Lead
Each team should pick one person to act as the lead, who will:
* Fork the main repository
* Manage the shared branch
* Add teammates as collaborators to the fork

## 2. Set Up the Team Development Branch
The team lead should:
* Fork the main repository (again)
* Clone it locally:

    `git clone https://github.com/<lead-username>/P-A_ML_Fall2025.git`

    `cd P-A_ML_Fall2025`

* Create a new team development branch:

    `git checkout -b dev_<teamname>`

* Set up the following folder structure at the root of the repo:

```text
final_version/
  ├── code/
  ├── documentation/
  └── README.md
sandbox/
```


>[!Tip] 
> The `sandbox/` folder is for work-in-progress. Move files to `final_version/` only when they’re reviewed and ready for a pull request.

>[!WARNING]
> Do NOT push big data files onto repositories!

The `final_version/README.md` should include a list of teammates, a list and brief description of all files in the code/ and documentation/ subfolders.

## 3. Add Collaborators to Your Fork

To allow your teammates to collaborate on your fork:
* Go to your fork on GitHub
* Click on the Settings tab
* In the left sidebar, click Collaborators
* Under “Manage access,” click Add people
* Enter your teammates’ GitHub usernames and invite them
Once accepted, they will have write access to your fork and can push to the dev_<teamname> branch.

## 4. Use GitHub Projects (Optional but Recommended)

To manage tasks and track progress:
* In your fork, go to the Projects tab
* Create a new Project:
   * Select the "Team Planning" template 
   * Give a name to the project (e.g., "Team <TeamName> Tasks")
* Add columns like "To Do", "In Progress", and "Done"
* Add cards for tasks, bugs, or milestones

✅ Using [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-project-templates-in-your-organization) can help your team stay organized and divide work efficiently.