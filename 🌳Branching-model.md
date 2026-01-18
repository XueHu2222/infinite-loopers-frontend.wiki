## Our choice - Git Flow
We chose Git Flow as our branching model, because it gives us clear structure for managing multiple releases, stabilizing code before deployment, and handling urgent hotfixes when needed. It provides long-lived branches like main for production and develop for ongoing work, as well as temporary branches for features and hotfixes. This allows us to develop new features while keeping releases stable. 

We didn’t choose GitHub Flow because, while it is simpler and good for very short-lived feature branches, it doesn’t give enough structure for our needs. Our project requires managing multiple active releases, stabilizing them before deployment, and applying hotfixes to older versions. Since GitHub Flow merges everything directly into main, it’s harder to separate ongoing development from release preparation and maintain older versions safely. 

### Core principles of our branching model
* A stable production branch (**main**)
* Separating ongoing development (**develop**) from production
* Using **feature** branches for new work
* Using **hotfix** branches to fix production issues

## Branches:
### Main
* Contains only production-ready code; 
* Direct commits are not allowed; 
* Changes reach main only through the **develop** branch;

### Develop 
* Used for ongoing development;
* All new features are merged into this branch after they are reviewed;

### Feature branches (feature/<name>)
* Used to work on new features;
* Feature branches are created from **develop** and merged back into **develop** when finished;

### Hotfix branches (hotfix/<name>)
* Used to quickly fix bugs in the production;
* Hotfix branches are created from **develop** and merged back into **develop**.

<img width="1028" height="464" alt="Untitled (1)" src="https://github.com/user-attachments/assets/71aff6fa-f635-4a82-b05d-94076b0bd533" />
