## Dependencies

Our website uses [yarn classic](https://classic.yarnpkg.com/en/docs/install) as our package manager. Yarn Classic is most easily installed through [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm), which can be installed from the [Nodejs installer](https://nodejs.org/en/download/) or Node version managers as mentioned in the [npm documentation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). Once you have `npm`, you can run `npm install -g yarn` to install `yarn` globally on your system.

## Launching the Website

When you have a terminal opened in this repo, running `yarn dev` will launch the website on your local machine. You can then access the website through your web browser. You can update the files, and the site will refresh once they are saved.

## File Structure
The `pages` folder holds all accessible pages from the website. Any Javascript file in the `pages` folder will be a route - for example, if you're hosting the website at `localhost:3000`, you can access the page that `roommates.js` creates by going to `localhost:3000/roommates`.

The `components` folder is used for modular React components that make up the pages.

The `firebase` folder is for backend firebase code.

The `constants` folder are for values used across the website to maintain consistency.

The `styles` folder is used for css files that can be used in the files. This can mostly be ignored, since the Material UI components can have their css properties set directly in the code.

## Development Workflow and Testing

When working on a new feature:
- Create a new Github branch. We've been using a convention of `your name/feature`, for example `aidan/roommate-page`, to clearly label our branches and their features.
- Once you've completed the feature, run `yarn lint` to ensure there aren't any errors, then make a pull request.
- Once you make a pull request, your branch will be automatically deployed on [Vercel](https://vercel.com/). This ensures that your branch does not have errors and can be deployed, and also allows anyone to click a URL and see your changes without having to build it on your own. If the Vercel deployment fails, look into the Vercel logs. If it's an error in your code, please fix and make a new commit. If it's an error with Vercel, contact the rest of the team and we'll look into it!
- The test suite will also run on your PR. If your code causes a test to fail, please check your behavior. Please also consider adding tests for any changes you are currently making to keep our code coverage high. Add tests to the `src/test` folder.
- Assign someone to review it. The best person to review it is someone who has worked on a similar feature to ensure consistency, but if you don't know who that is, feel free to request a review from anyone. If the person you request is ill-suited to review the code, they can forward the review to someone else.
- Once your code gets reviewed, if there are changes requested, implement the changes and request a re-review.
- Once your PR is approved, you are free to merge the PR into the main branch as long as they are no conflicts. We've defaulted towards squash-and-merge as our merge approach to keep our merge history clean.