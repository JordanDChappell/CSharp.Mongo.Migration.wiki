# Creating a release
**Publishing a GitHub release in this repository will trigger the continuous delivery (CD) action and push a new version of the library to NuGet.**

## Steps
1. Navigate to the 'Releases' page (https://github.com/JordanDChappell/CSharp.Mongo.Migration/releases)
2. Determine the next version number and prefix
3. Click 'Draft new release'
4. Select the 'Choose a tag' drop-down
    1. Enter the version number and prefix as the tag name, e.g. `1.0.0`
5. Enter the version number as the release title
    1. **Note:** this is used by the `cd` workflow to generate the package version
6. Click the 'Generate release notes' button to automate the release description
7. Scroll down and click the green 'Publish release' button
 