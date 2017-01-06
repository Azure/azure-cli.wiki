# Proposal: branch management
This is a proposal of managing branches in Azure Python CLI git repository.

## The challenge
Today, `master` is the only official branch. All the changes are merged to the `master` branch as soon as the pull requests are signed off and CI automation tasks pass.

The model works fine if Azure CLI is a monolith product which is always shipped in one piece. However, this is not the case.

1. Azure CLI is shipped on its own schedule to the different package management ecosystems. It is shipped to PIP with its component upgrade feature enabled. It is also shipped in apt-get, brew, and other package management system with its component upgrade feature disabled. 
2. The various command modules are being developed and skipped on the different schedules. In additional to the release schedules, their ownership is different.

When the `master` branch is jammed with changes from all features teams:

1. When one command module decides to release there could be other half finished feature in `master` branch. While it needs to stabilize its build, various check in made into `master` branch may further destabilize it.
2. When Azure CLI needs to release, it may not be able to find a commit in the `master` branch that contains all the stabilized versions of the command module.

## The principle
The basic principle of the following proposal is simple:

1. The `master` branch is the official branch and should act like one. Therefore at any point of the time, build from the `master` branch give you a ship ready  CLI.
2. The command modules are developed one their own branches. The feature teams can decide how they organize the branches. To merge the changes to `master` following criteria must be met:

    1. The command module’s version number must be increased. It can be the major version change, minor version change or more commonly patch version change. [Semantic Versioning 2.0.0 - Semantic Versioning](http://semver.org/)
    2. The command module must be ship-ready with this change,  though it is not required to do so.

The goal is to ensure `master` branch is ship-ready. Since all the changes made into `master` branch represent a successful upgrade to a command module (Azure CLI Core itself is considered as a module as well), at any point the time, the `master` branch is a stack of feature completed components.

## The practice

Here’s a few demonstration of the common activities in the git repository under this branch management proposal.

### CLI release

The scheduled CLI release date is approaching. Azure CLI team is preparing for the CLI release.

1. Derek build CLI from `master`
2. A release build finishes before his luggage is back. 

### Command modules release and merge to master

__storage__ feature team has just finished a few new commands. With these new features, they decide to release a new version of the storage component.

1. Feature team cleans up the code on the already existed feature branch named `storage-feature`.
2. The rebase the `storage-feature` on to the latest `master` branch.
3. Clean up the codebase after the rebase and ensure all the tests pass.
4. Send out the PR.
5. Once the PR is signed off, create a release commit, which includes release update and is also used to notify the build system for a new command module release build.
6. Merge to the `master` branch

### Core breaking change

A fix in the _core_ will break all the command modules.

1. Since it is across the board change, the `core-change` branch is set up to touch all the imaged command module as well core code.
2. The command module teams should be notified about the change and all the emotional breakdown are anticipated.
3. Rebase `core-change` onto latest `master`.
4. Add multiple release commits for all the command modules involved in the change.
5. Send out the PR.
6. Once the PR is signed off, create release commits for all the command module involved.
7. Merge to the `master` branch.

### Nightly build

The brave users ask for cutting edge features and we shall deliver. Since the `master` branch is only the adult in the room, building nightly from it would be so boring. However, since feature developing is scared on different branches, the `dev` branch doesn’t exist. So here’s how nightly build is generated:

1. The build server recognizes nightly branch for each feature with a conventional name. For example `VM-dev` represents the nightly branch for the _vm_ module. 
    * If such branch doesn’t exist, the build server builds from `master` branch. 
    * If the nightly branch falls behind the `master` branch, meaning the feature team is slacking, the build server builds this command module from `master` branch.
2. The feature team themselves manages the cadence of the nightly branch. They decide when to reverse integrate from `master` branch when to merge `feature` branch to `dev` and even when to delete it if `master` is cool enough to be nightly.
3. The build CI will tag the nightly build with a timestamp in its revision number so as to ensure nightly builds are forward rolling.

Some expected concerns regarding this nightly build model are expected, here’s some answers:

1. Could it be too much for if for every module there is a nightly branch? The answer is no. For modules which are not actively been developing, just delete their `dev` branch. After all,  `master` represent the latest for them.
2. Could mismatch happen? The answer is maybe. But this falls in the expectation of nightly. Most of the mismatch should happen between _core_ and _command modules_. “Core breaking change” addressed this scenario.
3. Could a nightly branch be ignored for too long? The answer is yes, but this can be addressed by smart infrastructure and automation mechanism. Build server can check how behind a nightly branch is and issue warning or eventually disable it if the feature is lagged behind.


About is the first draft of the proposal. Feedbacks are welcome.
trdai@microsoft.com