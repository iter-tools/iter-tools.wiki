### Prerelease checks
* Update changelog
* update code coverage

### Release an RC
```
npm version prerelease --preid=rc
git push
git push --tags
npm publish --tag rc
```

### Release a preview version
```
npm version prerelease --preid=next
git push
git push --tags
npm publish --tag next
```

### Release
```
npm version [major | minor | patch]
git push
git push --tags
npm publish
```
