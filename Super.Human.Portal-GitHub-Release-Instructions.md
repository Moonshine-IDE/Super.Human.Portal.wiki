1. Update the CHANGELOG.MD file

2. Update the version in pom.xml removing the -SNAPSHOT suffix and commit. Push the branch you are working on:
```
git add Super.Human.Portal_Royale/pom.xml
git commit -m "Update pom.xml for release"
git push
```

3. Create a new annotated tag, either by using GitHub UI or by invoking a git command:
```
git tag -a v0.0.0 -m "Create v0.0.0 release"
git push --tags origin
```
- be sure to use the same version as in pom.xml

4. GitHub release workflow will be triggered automatically. The result will be a release in a draft state. You can now test the final artifact, modify the release body text, ensure the CHANGELOG link works, etc.

5. When you're ready, publish the release
6. Bump the version in pom.xml, restore the -SNAPSHOT suffix, and commit


To do a full release, see the instructions [here](https://github.com/Moonshine-IDE/Super.Human.Portal/tree/main/release).