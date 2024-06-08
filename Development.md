# Development

## Table of Contents
- [Development](#development)
  - [Table of Contents](#table-of-contents)
    - [Dev Environment](#dev-environment)
    - [Dev Workflow](#dev-workflow)
    - [Dev Hours](#dev-hours)
    - [Github Projects](#github-projects)
    - [Templates](#templates)
    - [Branches](#branches)
    - [CI/CD Pipeline](#cicd-pipeline)
      - [Protections](#protections)
      - [Testing](#testing)
      - [Playwright + E2E Testing](#playwright--e2e-testing)
      - [Prettier + ESLint](#prettier--eslint)
    - [Documentation - JSDoc](#documentation---jsdoc)

### Dev Environment

As a team of 11 Developers, we primarly used **VSCode** as our main IDE as well as **Github** for version control. We leveraged heavy into using *rulesets*, consistent naming protocols, and *pull requests* to ensure that our code was clean and organized.

As for dependencies, as soon as you clone the repository, you can run `npm install` to install all the necessary dependencies. We used `npm` as our package manager and `jest` as well as `playwright` for testing. 

### Dev Workflow

We followed a strict Agile workflow, with 2 week sprints. Every Day we would have a standup ping, autonomously pinged by *Slackbot* to ensure that we were all on the same page. This allowed for consistent and **streamlined knowledge sharing** and ensured that we were all on the same page and aware about where the project was going. 

The things we asked every day at 10AM were: 
1. What did you work on Yesterday?
2. What are you working on Today?
3. Any Blockers?
4. How busy are you(1-5)
5. Any upcoming scheduling issues(i.e. can't come to the meetings/can't come to Dev Hours)

![Check-in](assets/development/Checkin.png)

We learned from our **last retrospective** that we need to be more **transparent** and **communicative** with each other. We also learned that we need to be more **proactive** in our communication and that we need to be more **open** to feedback. Thus, the daily standup allows for *Everyone* to know what everyone else is working on and allows for a more **open** and **transparent** environment. This also helps pair programming teams because if a person is stuck or a team is stuck, other devs who are less busy can help out.

### Dev Hours

Something novel that we decided to do was to have **Dev Hours**. A time every weekend on Saturday where the team leads would chunk out a recurring 4-hour time block where we would all work on the project together. This allowed for a more **collaborative** and **team-oriented** environment. This developed a *routine* and allowed for a more **consistent** and **streamlined** development process rather than last-minute crunches(something we learned from our warmup exercise). 

![Dev Hours](assets/development/DevHours.jpg)

### Github Projects

We bounced around between different toolings to keep track of tasks, Ultimately to keep our *Dev Stack* as minimal as possible, we decided to use **Github Projects**. This allowed us to keep track of tasks, assign them to people, and keep track of what was done and what was not. We can also link code efforts/branches and Pull Requests to given issues and also analyze the velocity of the team and see what progress developers are making. We can also allocate issues to each sprint and keep track of our backlog, allowing for an **incremental** and **iterative** development process(akin to Agile Process). 

This leveraged us to have a more **organized** and **streamlined** development process.

![Github Projects](assets/development/Tracking.png)

As you can see, as we near the end of our *catch-up sprint*, we have very little backlog and are ready to offload this project for future developers. 

![Progress](assets/development/Progress.png)

We also leveraged using *Github Project Workflows* to automate/link our task-tracking with tangible code efforts, i.e. when a developer creates a Pull Request or when team leads create issues, we can link them to the project board and keep track of what is being done and what is not.

### Templates

We also leveraged using **Github Templates** to ensure that our Pull Requests and issues were consistent and that our code was clean and organized. 
Issues had three components: 
1. **Description**: What is the issue about?
2. **Frontend**: What is the frontend component of the issue?
3. **Backend**: What is the backend component of the issue? If any
4. **Dependencies**: Are there any external libraries or dependencies that need to be installed?

This allowed for a more **consistent** and **streamlined** development process. Developers knew nearly everything of what they would have to do before they even started the task. 

![Issues](assets/development/Issues.png)

Issues followed this template and were consistent across the board.
![Issue Template](assets/development/ExIssue.png)

Pull Requests were made by developers and were reviewed by **team leads** before being merged as well as **two random developers**. This was not an enforced rule, but rather adopted by the team to ensure that the code was clean and organized. Our Github Action Pipeline was unauthorized to merge code that did not get approval, so we disabled the ruleset that mandated that pushes had to be via Pull Requests.

![Pull Request](assets/development/ExPR.png)

### Branches

We followed a **Gitflow** branching strategy. We had a `main` branch that was always deployable and a `dev` branch that was the main branch that we worked on. We also had `feature`, `docs` and `test` branches that were branched off of `dev` and merged back into `dev` when the feature was complete.

For each issue, a new branch was created and was merged back into `dev` when the issue was complete. This allowed for a more **organized** and **streamlined** development process.

Naming conventions followed: `feat/name/description`, `docs/name/description`, `test/name/description` that allowed for checkouts to be easier to navigate. We also consistently pruned our branches and deleted them when they were no longer needed(i.e. after a Pull Request.)

### CI/CD Pipeline

A developer on their local machine would: 
1. Conduct unit testing on their code
2. Comment their code according to JSDoc standards
3. Ensure that their code is properly formatted(using prettier + eslint)
4. Use `git pull origin dev` and `git pull origin main` to ensure that their branch is up to date with the latest changes and can be merged without conflicts
5. Ensure that their code is properly documented and that the PR is descriptive and informative (see [DevDocs](../../source/project/docs/DevDocs) folder for more information)

On the cloud we offer protection for both the main and dev branches to ensure that no code is merged without proper testing. The only people that can override this are the project owners(@Arnav, @Samvrit) to bypass any issues that may arise.

#### Protections

We have branch protection rules in place to ensure that no code is merged without proper testing. Status checks and reviews are required to ensure that the code is properly tested and reviewed. On top of the code owners, we the team leads will randomly assign two other developers to review, test and approve the code. This will cycle for each PR and only once linting, testing is complete, then the PR can be merged into the `dev` branch.

#### Testing

We will be using **Jest** for our unit testing, and will be exploring **E2E** testing frameworks in the future. The JEST environemnt is fully configurable and ready for use as we currently have a `__tests__` folder that contains all of our unit tests. Each script or `.js` file in our `components` folder will have a corresponding test file in the `__tests__` folder if it can be unit tested. Developers are expected to come up with their own test cases and other reviewers can also come up with their own test cases. The Jest environment is also saved locally as a Dev dependency and can be run using `npm run test` to run the entire unit test suite. The Action will also run the test suite on **every** push to a branch to ensure that functionality is not broken upon making changes. Even on PRs, the test suite will run to ensure that the code is properly tested before being merged.


#### Playwright + E2E Testing

We will be using **Playwright** for our E2E testing. Since our app is launched using Electron, we can use Playwright to test the functionality of our app. In our `__tests__` folder, we have folders for `E2E` tests. On a developers local machine, they can run `npm run test:e2e` to run the E2E tests. We had difficulty setting up the Github Action, so we have both developers and reviewers run the E2E tests on their local machine.

#### Prettier + ESLint

We are using Prettier to ensure that our code is properly formatted. Although we had other options(see ADR regarding Prettier), we decided to utilize Prettier due to its integration with ESLint and its ease of use. This combined with ESLint ensures that we obey the proper Javascript standards as well as correctly format our code. This ensures the maintainability and readability of our codebase for future developers who wish to expand on the project, and heavy effort was made to revise and properly configure both Prettier and ESLint to ensure that our code was properly formatted and linted.

### Documentation - JSDoc

We are using JSDoc to ensure that our code is properly documented. While there were other frameworks like Mocha, we decided to use JSDoc due to its similarity in deploying an html page with the documentation, as well as being relatively lightweight and user-friendly. A automatic Github Action was set up to ensure that developers need not worry about the documentation, and that the documentation was automatically generated and pushed to the `dev` branch and built to deploy on the web. Github Pages handles our development and an automatic Action was set up to ensure that **there was always working code and that was visible to stakeholders and developers**(CD). 

Thank you for reading our Development Process!

[Back to Top](#Development)