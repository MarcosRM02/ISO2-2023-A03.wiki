# Semantic Versioning

The semantic versioning we will use will ve v<Major.Minor.Patch>
* Major: The major number will be only updated when a release version is launched (alpha, beta or final version)
* Minor: The minor number will be updated when any methods are added for that iteration.
* Patch: The patch number will be updated when the code is available and in the testing section, regarding to fixing bugs.

# Branching

The branching in GitHub will be as follows:

* We will have one branch _main_ that will contain the release versions
* We will have one branch Client and one branch Server; the Client branch will contain different sub-branches regarding to the type of user, and each sub-branch will contain different branches: master, hotfixes, develop and features
* We will have one branch for testing the code