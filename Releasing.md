1. First, make sure your local repo is fully up-to-date.

```bash
git checkout main
git pull
```

2. Run gitversion to get the version tag from the "InformationalVersion" property. Example: 0.1.0-ci.102+Branch.main.Sha.f32c6464d690df26e059321c9168f09d12b99e99.

```bash
gitversion
```

3. Create a tag with the version number and push it.

```bash
git tag -a <version> -m "<version>" 
git push origin <version> 
```

4. The CD workflow will pick up the release, build and upload the MSIs to the Assets of the Release.

5. Go to the tag and 

6. Fork winget-pkgs if not yet forked. If previously forked, refresh it:

```bash
git remote add upstream https://github.com/microsoft/winget-pkgs.git
git remote -v (check the upstream is set)
git checkout master
git fetch upstream
git merge upstream/master
git push origin master
```