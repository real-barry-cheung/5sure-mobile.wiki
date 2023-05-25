# Installation and getting started

To get started, make sure you have git installed on your machine and clone this github repo: `git clone git@github.com:StanfordCS194/win2023-team19.git`

The code for the backend is in the backend folder, the code for web app (the dispatcher side) is in the dispatcher folder and the mobile app (the rider/user side) is in the mobile_app folder.

## Mobile App

In order to launch the mobile app you will need to follow these steps:

1. Install Expo CLI for your desktop and the Expo Go app for your mobile device. Follow [these instructions](https://docs.expo.dev/get-started/installation/) on Expo’s website.
2. Make sure the proper project dependencies are installed by running 
`npm install`
3. Start the development server by running 
`npx expo start`
4. Use your phone's camera to scan the QR code that pops up on your computer's terminal. 
5. The mobile app should launch automatically within the Expo Go app on your phone.

Alternatively, if you wish to run the mobile app on your desktop rather than on your mobile phone, you can press `i` on your keyboard after running `npx expo start` to launch a simulator on iOS for the app. To do this, you must have Xcode installed on your computer.


## Website 

The website was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

### Available Scripts

In the project directory, you can run:

#### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

#### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

#### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

#### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

### Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

#### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

#### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

#### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

#### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

#### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

#### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)


## Backend

### Installation
 To run the backend, you will have to get postgres running locally. 
#### Postgres Installation

On MacOS, run: `brew install postgresql@14`

To start the postgres service locally, run `brew services start postgresql@14`

(When you want to stop database, the function is the same, but replace `start` with `stop`)

To get postgres loaded up with our project database tables, run: 

`psql -h localhost -u $(whoami) -d postgres`

Once you are in the psql terminal, run
`CREATE DATABASE project;`

To load the table structure in your postgres, navigate to the `backend` directory and run:
`psql -h localhost -d project -U "$(whoami)" -p 5432 -a -q -f ./database/database-init.sql`


### Running Backend Server

Once your postgres is up and running, you can start the backend by running these two commands from the `backend/webserver` directory:
- `npm install`
- `nodemon server.js`

# Developer Workflow
1. Once you have cloned the repository, open it in an IDE of your choice (we suggest [VS Code](https://code.visualstudio.com/)).
2. Every time you come back to work on the code, make sure you pull the latest main changes by running
`git pull origin main`.
You also can use just the `git pull` command from any branch to pull the changes for a specific branch
3. Create a new branch for your work by running
`git checkout -b <branch_name>`. You can switch to an existing branch by running `git checkout <branch_name>`
4. You can initialize the remote (or online) version of your branch to follow your local branch on your machine by running `git push --set-upstream origin <branch_name>`
5. Make sure you test your code locally before pushing it.
6. You can choose your modified files (that you want to push) by running `git add <filename/directory>`. Alternatively, you can use `git add .` to include all files
7. To check that all the necessary files have been added, you can run `git status`. This command is also helpful to see the status at any time (what branch you are in, if you are any commits ahead/behind etc.)
8. Now commit your code by running `git commit -m "<message>"`. Make sure your commit message is descriptive.
9. Push the changes to the remote branch by running `git push`
10. Now go to the github repository in a browser and select "New pull request".  Choose "compare" to be the branch you have added code in and "base" to be main.
11. Verify that everything looks good, add reviewers and necessary details. Now create the Pull Request.
12. Merge upon approval from reviewers 