* Create new branches that map to issues and subissues. Only do merges into master
* Name your branches Issue000x-DescriptiveName
* Map all commits to an issue by using #commitNumber in the commit message
* Run all the tests before committing. Only commit compilable code.
* Assign all issues to a milestone and to a blue (type) and green (component) label

### Creating a Release
Copied from the TaskNav project, needs editing

In the TaskNav project, releases map 1-to-1 with milestones (at least, for now).

    Increment the release number in the pom.xml file.
    Make sure all issues are closed and there are no unmerged branches or commits.
    Run all the unit tests.
    Run the application in build mode and try some test scenarios.
    Build the application and run it in deployment mode and try some test scenarios.

If everything worked:

    On the repository main page, select Releases
    From there, create a new release.
    As tag version, enter v<MN>, where <MN> is the Milestone number. For example, for Milestone 0.1, we would have the release tag as v0.1.
    In the Release Title field, enter Release <MN>, where <MN> is the Milestone number. See 3, above.
    In the description, copy the exact description from the corresponding Milestone (copy the Markdown text).
    Do no add any binaries (for now). With Spring these are enormous.
    If the Milestone number starts with 0, check the "pre-release" checkbox.
    Click the Publish release button.
    Navigate to the Milestone description.
    Click "Close".
