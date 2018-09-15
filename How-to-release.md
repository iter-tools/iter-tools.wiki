### Release a RC
```
npm version prerelease --preid=rc
git push
git push --tags
npm publish --tags rc
```

### Release a preview version
```
npm version prerelease --preid=next
git push
git push --tags
npm publish --tags next
```

### Release
```
npm version [major | minor | patch]
git push
git push --tags
npm publish
```
