# Update the version
When releasing external task client js, please adjust the [version](https://github.com/camunda/camunda-external-task-client-js/commit/c7bb654b1430018963aab3d361e4c654f166f11d) in package.json.

# Update the CHANGELOG
Document the new version changes in [CHANGELOG](https://github.com/camunda/camunda-external-task-client-js/commit/8766745bb6dbca52c5ad2c6c8a5dd959ffbacc88).

# Publish the artifact
Execute the following:
```
npm login
npm publish
```
If the publishing is successful we will receive an email "Successfully published camunda-external-task-client-js@1.0.0",
you can also go to https://www.npmjs.com/ login and check which is the latest version.

(In case of issues you can unpublish artifact but be aware that you cannot publish the same version again.)

# Update the version in the examples
The examples are not packaged in the published artifact but we need to update the client version for each release:
https://github.com/camunda/camunda-external-task-client-js/commit/6c1c9d57477c82661f9ee23aadc08b9010bada06
https://github.com/camunda/camunda-external-task-client-js/commit/e4d30511391852cd835951bf15dd629df1291659

# Testing
To test the new artifact please run the [examples](https://github.com/camunda/camunda-external-task-client-js/tree/master/examples).

# Create new tag
You can do it via the git command or github in the [release](https://github.com/camunda/camunda-external-task-client-js/releases) page.

