Following a release approach to updates, we may not want to accept pull requests directly to the master branch. Here is a work flow you can use to merge changes.

```
git co <release-branch>
git remote remove upstream
git remote add upstream git@github.com:<contributor>/just-not-sorry.git
git pull upstream <contributor branch>
```
Resolve merge conflicts
Verify change works in local version of extension
Run tests via `SpecRunner.html`
```
git add .
git commit -v
```
Use contributor commit message; be sure to @ contributor
```
git push origin <release branch>
```

Open a pull request from the `release` branch to the `master` branch. Add a comment when ready for deployment. Don't forget to bump the version number!