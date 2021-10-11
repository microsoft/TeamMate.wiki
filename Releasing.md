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

5. Go to the Releases edit the draft release.
* Add release notes using the "Auto-generate release notes".
* Remove all entries that are bugs within the release itself (ones that were never public).
* Uncheck "This is a pre-release".
* Publish the release.
* Copy the link to Microsoft.Tools.Teammate.Production.msi to your notes (e.g. https://github.com/microsoft/TeamMate/releases/download/0.1.1-ci.111%2BBranch.main.Sha.610914adb6897c1dea5ecd33af94e71c29b39a33/Microsoft.Tools.TeamMate.Production.msi). Will be needed below.

6. Fork winget-pkgs if not yet forked. If previously forked, refresh it:

```bash
git remote add upstream https://github.com/microsoft/winget-pkgs.git
git remote -v (check the upstream is set)
git checkout master
git fetch upstream
git merge upstream/master
git push origin master
```

7. In winget-pkgs, go to manifests\m\Microsoft\TeamMate.

8. Create a new directory with the MajorMinorPatch version (e.g. 0.1.0.0).

9. Copy the previous versions' Microsoft.TeamMate.yaml into the new directory.

10. Download locally the release's Microsoft.Tools.TeamMate.Production.msi and run:

```bash
winget hash -f <MSI path>
(Copy the sha256 value)
```

10. In the manifest, update:

* PackageVersion: "MajorMinorPatch"
* InstallerUrl: "URL for the Microsoft.Tools.TeamMate.Production.msi"
* InstallerSha256: "The sha256 value from above"

11. Verify the syntax by executing the following command:

```bash
winget validate <path-to-manifest>
```

12. Test the install by executing the following command:

```bash
winget install -m <path-to-manifest>
```

13. Boot TeamMate, verify it works.

14. Commit and push.

15. Create a PR in the winget-pkgs fork to contribute back to the main project. Go through the approval process.

16. Update GitVersion.yml in TeamMate with the next version and send a PR.

17. Done.

