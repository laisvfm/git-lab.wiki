# Corporate Workflow and Conflict Resolution

In a company's day-to-day, the `main` branch is protected. No one alters it directly. The official workflow is always done through **Pull Requests (PRs)**.

## The Intern's Workflow (How to work safely)
1. Create and switch to your branch: `git switch -c feature/my-task`
2. Work, add, and commit: `git commit -m "feat: my changes"`
3. Push to the cloud: `git push -u origin feature/my-task`
4. Go to GitHub and open the **Pull Request**.

## How to Resolve PR Conflicts (The Merge button turned gray!)
If GitHub blocks the PR because someone altered the exact same file as you in `main`, bring the fight to your local machine:

1. Ensure you are on your branch: 
   `git switch feature/my-task`
2. Pull `main` to force the conflict locally: 
   `git pull origin main`
3. Open the problematic file, delete the Git markers (`<<<<`, `====`, `>>>>`), and leave only the correct final version.
4. Package the resolution:
   `git add .`
   `git commit -m "fix: resolve merge conflicts with main"`
5. Update the PR:
   `git push` (The button on the website will turn green!)

## Golden Rules and Quick Tips
* **The Pull Rule:** Whenever a Pull Request is approved and merged on the site, go back to your terminal, switch to main (`git switch main`), and update your local machine (`git pull`) before deleting branches or starting new tasks.
* **Deleting Files:** Instead of using `rm` and then `git add`, use the shortcut **`git rm filename.txt`**. It deletes the file from your hard drive and immediately stages the deletion.
* **The Peace Command:** If Git ever complains about divergent timelines, run `git config --global pull.rebase false` to set the traditional merge as your default strategy.