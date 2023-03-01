## Adding a Library
Run `yarn add <name-of-library>`. Do not run `npm add`, as we're using `yarn` and this will add unwanted files like `package-lock.json`. This will change the `yarn.lock` file, please commit the changes so we can all maintain the same dependencies.

## yarn.lock

The `yarn.lock` file is an internal file used by `yarn`, our package manager, to manage files. If you have a merge conflict when merging your branch with main, you can run `yarn install` to resolve the merge conflict automatically.

## Firebase Private Keys

If you are manipulating the firebase database with an admin account, you have a `serviceAccountKey.json` file with a private key. If this file is pushed to github, it is leaking admin credentials and anyone who finds the file can access our database with admin privileges. Google will send an email letting us know this has happened. If this happens, go to the Google Cloud Console, go to Admin Accounts, click on the Service Account, click on the Keys tab, and delete the leaked key. The leaked key now has no permissions and database secrets are no longer exposed.