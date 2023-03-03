Each Spire release is a git-tag taken on the HEAD of a release branch. Our `spire-agent` build downloads assets for a given tag, in order to get the tag and the hash we have to push the new release branch to our fork.

In order for us to obtain the git-tag _and_ the associated hash, we need to:

- Checkout the branch that owns the hash the git-tag belongs to
- Fetch and update tags
- Use the sync button to update the main branch on the GitHub GUI (for posterity)

1. Clone the fork.

    ```bash
    git clone git@github.com:Cray-HPE/spire.git
    cd spire
    ```

1. Add the upstream repository.

    ```bash
    git remote add upstream git@github.com:spiffe/spire.git
    git fetch upstream
    ```

1. Checkout the release branch from upstream and push it to our fork along with any tags.

    ```bash
    git checkout release/v1.7.0
    git push --set-upstream origin release/v1.7.0
    git fetch upstream --tags
    ``` 
1. To trigger a build, we have to create and push the latest tag by itself.

    ```bash
    tag="$(git describe --tags)"
    git tag -d ${tag}
    git push origin --tags
    ```

1. Update the workflows to build only what we care about.

    - Cherry-pick this commit:

        ```bash
        git cherry-pick 578bb2c1819be3685e0e5664bfc73f58f43b14bf
        ```

    - Fix the conflicts; accept all of our changes but align the `GO_VERSION` to what's in the upstream workflow

    - Once the cherry-pick is done, take the tag from earlier and push it

        ```bash
        git tag ${tag}
        git push
        git push origin --tags
        ```

1. Verify that the build has started: https://github.com/Cray-HPE/spire/actions/workflows/release_build.yaml

1. Update the main branch using the sync button on the GitHub page.

    > NOTE: This is for posterity, the git-tags never match any hashes on the main branch for Spire. Updating this simply updates the landing page to show the current codebase.
