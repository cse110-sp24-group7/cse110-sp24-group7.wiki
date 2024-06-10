# Developer Guide

## Table of Contents
- [Developer Guide](#developer-guide)
  - [Table of Contents](#table-of-contents)
  - [Cloning the repo](#cloning-the-repo)
  - [Setting up the environment](#setting-up-the-environment)
  - [Running the project](#running-the-project)
  - [Packaging the project](#packaging-the-project)
  - [Testing the project](#testing-the-project)
    - [Unit tests](#unit-tests)
    - [End to End Tests](#e2e-tests)
  - [Repo Composition](#repo-composition)
  - [Frontend](#frontend)
  - [Middleware](#middleware)
  - [Backend](#backend)
  - [Documentation](#documentation)
  - [Tests](#tests)
  - [CI/CD](#cicd)

## Cloning the repo

To clone the repo, run the following command:
`git clone git@github.com:cse110-sp24-group7/cse110-sp24-group7.git` via SSH git cloning to get the latest version of the repository. 

## Setting up the environment

Our project uses **Node.js** and **npm** to manage dependencies. To install Node.js, visit the [Node.js website](https://nodejs.org/en/download/). NPM is included with Node.js, so you don't need to install it separately. Our project primarily uses Node versions between `18` and `20`, and an `npm` version of between `9.2.0` and `10.5.0`. Our project was primarily developed using Visual Studio code with a `npm` version of `10.5.0` and a `node` version of `20.12.0`. 

You can confirm that you have Node.js and npm installed by running the following commands in your terminal:
```
node -v
npm -v
```
Run `npm install` to install all the dependencies for the project. All of these dependencies are listed in the `package.json` file.

## Running the project

Our project uses **Electron** to run a PWA for our App Functionality. To run the project, run the following command:
`npm start`, this will generate a new window with the app running on a **Chromium** browser connected to you rlocalhost. 

## Packaging the project

To package the project, run the following command:
`npm run make`, this will generate distributables/installers in the `out` folder that is recognized by your OS. 
These installers range from `.dmg` to `.exe` to `.zip` depending on the OS you are running. 

## Testing the project

We have two types of tests in our project: **Unit tests** and **End-to-End tests**.

### Unit tests

Using **Jest**, running `npm test:unit` will run all the unit tests in the `__tests__` folder. These unit tests are primiarly for our file Manager system in `source/project/scripts/fileMgr.js` and our Database system in `source/project/scripts/database/dbMgr.js`. 

## E2E Tests

Using **Playwright** running `nom test:E2E` when you have a valid version of `node` installed will run all the tests in `__tests__/playwright` that grab files from the `fileSource` folder. Make sure that you clear out any files that are already in the file, or decide to make a script that does that for you automatically! The test will then run tests for different types of browsers: Chromium, Firefox, Webkit(Safari), and you can see the results via running `npx playwright show-report`. 

## Repo Composition

## Frontend

All frontend components are stored in the `source/project/components` folder. Each component is stored in its own folder, with the component's HTML, CSS, and JS files stored in the same folder. We have components for the following:
1. **Main View**: The main page of the app, where users can see their tasks and add new tasks.
2. **Task**: A single task, which displays the task's name,description, due date, label, and priority.
3. **Journal**: A journal entry, which displays the journal's name, description, and date and label. 
4. **All Tasks**: A list of all tasks, which is a separate view from the main view.
5. **Filter**: A filter that allows users to filter tasks by label, priority, and due date on the *All Tasks* view.
6. **Vault**: A vault that allows users to store their files and code snippets, interfaces with `fileMgr.js`. 


## Middleware

Electron Manager and all the intermediate functions are stored in the `source/project/scripts` folder. This includes the `database/dbMgr.js` which houses initializing the database, and all the routes for: 
1. Adding Tasks
2. Deleting Tasks
3. Updating Tasks
4. Getting Tasks
5. Adding Journals
6. Deleting Journals
7. Getting Tasks based on a Filter

The `fileMgr.js` houses all the functions for interfacing with the file system, including:
1. Adding Files
2. Deleting Files

## Backend

The backend is all on the user's local machine, and setting up the filesystem using *Electron* is stored in `main.js` and `preload.js`.

## Documentation 

All documentation is stored in the `docs` folder. This includes the developer provided `DevDocs/` and the auto-generated `JSDocs/` that can be triggered manually by running `npm run jsdoc` or on an automatic basis via Github Actions.

## Tests

All tests are stored in the `__tests__` folder. This includes the `unit/` tests for the `fileMgr.js` and `dbMgr.js` and the `e2e/` tests for the `main.js` and `preload.js`. We also have E2E tests initially written using `jest-puppeteer` but these tests have since been deprecated to `playwright` and are stored in the `playwright/` folder.

## CI/CD

All workflows are stored in the `.github/workflows` folder. This includes the actions we have cover: 
1. **Testing**: Using Jest for unit testing on every push in `tests.yml`
2. **Documentation**: Using JSDocs for documentation on every push in `docs.yml`
3. **Linting:check**: Using ESLint and Prettier for linting on every push in `lint-check.yml`
4. **Linting:fix**: Using ESLint and Prettier for linting and fixing `lint-fix.yml`
5. **Building/deploying Docs to Website**: Building all auxiliary documentation and JSDocs and deploying on the web using Github Pages in `dev_build.yml`