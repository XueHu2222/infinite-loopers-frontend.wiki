## Our choice - Git Flow
We chose Git Flow as our branching model, because it gives us clear structure for managing multiple releases, stabilizing code before deployment, and handling urgent hotfixes when needed. It provides long-lived branches like main for production and develop for ongoing work, as well as temporary branches for features and hotfixes. This allows us to develop new features while keeping releases stable. 

## Differences with other branching models - why we did not choose another model
We didn’t choose GitHub Flow because, while it is simpler and good for very short-lived feature branches, it doesn’t give enough structure for our needs. Our project requires managing multiple active releases, stabilizing them before deployment, and applying hotfixes to older versions. Since GitHub Flow merges everything directly into main, it’s harder to separate ongoing development from release preparation and maintain older versions safely. 

### Core principles of our branching model
* A stable production branch (**_main_**)
* Separating ongoing development (**_develop_**) from production
* Using **_feature_** branches for new work
* Using **_hotfix_** branches to fix production issues

## Pros of our branching model
* Clear structure - each branch has a clear purpose 
* Stable production code - the **_main_** branch always contains production-ready code
* Separation of concerns - the ongoing development happens in the **_develop_** branch, while **_main_** stays stable
* Allowing developers to work independently on new functionality

## Cons of our branching model
* The model is more complex than GitHub Flow - it has more rules and branches 
* Our model is slower for small changes - every minor update requires creating branches and pull requests
* Long-lived branches (the _**feature**_ branches) may cause merge conflicts if they are not merged regularly into **_develop_**

## Branches:
### Main
* Contains only production-ready code; 
* Direct commits are not allowed; 
* Changes reach main only through the **_develop_** branch;

### Develop 
* Used for ongoing development;
* All new features are merged into this branch after they are reviewed;

### Feature branches (feature/*)
* Used to work on new features;
* Feature branches are created from **_develop_** and merged back into **_develop_** when finished;
* Examples: _**feature/work-timer**_, **_feature/premade-tasks_**

### Hotfix branches (hotfix/*)
* Used to quickly fix bugs in the production;
* Hotfix branches are created from **_develop_** and merged back into **_develop_**.

<img width="1028" height="400" alt="Untitled (1)" src="https://github.com/user-attachments/assets/71aff6fa-f635-4a82-b05d-94076b0bd533" />
