# Tech Stack
- *Feel free to add to this page!*

## Next.js
- *“Next.js is a React-based framework for building server-side rendered (SSR) and statically generated web applications. It offers automatic code splitting, optimized performance, static file serving, and API routes out-of-the-box to make it easier to build fast, scalable, and secure web applications. Additionally, Next.js has built-in support for environment-based configuration and optimized production builds, making it a popular choice for developing production-ready web applications.”* - ChatGPT
- [Next.js 12 Tutorial (YouTube - Academind)](https://youtu.be/MFuwkrseXVE)
- [Next.js Website](https://nextjs.org/) / [Next.js Docs](https://youtu.be/MFuwkrseXVE)

## Firebase
- *“Firebase is a mobile and web application development platform by Google. It offers various features such as real-time database, authentication, hosting, cloud storage, and many more to help developers build and scale their applications.”* - ChatGPT
- [Firebase Website](https://firebase.google.com/) / [Firebase Docs](https://firebase.google.com/docs/) / [Firebase Auth Docs](https://firebase.google.com/docs/reference/js/auth.auth)
- [Firebase Fundamentals (YouTube - Firebase)](https://youtu.be/rQvOAnNvcNQ)
- [React Authentication Crash Course With Firebase And Routing (YouTube - WebDev Simplified)](https://youtu.be/PKwu15ldZ7k)

## Redux
- *“Redux is a JavaScript library for managing application state. It is often used with React to manage the state of a single-page application. Redux provides a centralized store for the application state and uses strict rules for updates to that state through actions and reducers. This helps to manage complex state changes and makes it easier to debug the application.”* - ChatGPT
- [Redux Website](https://redux.js.org/) / [Redux Docs (Getting Started)](https://redux.js.org/introduction/getting-started)
- [Redux in 100 secs (YouTube - Fireship)](https://www.youtube.com/watch?v=_shA5Xwe8_4)
- [Redux Tutorial (YouTube - The Net Ninja)](https://www.youtube.com/watch?v=iBUJVy8phqw)
- [Redux vs. React-Query (YouTube - Jack Herrington)](https://youtu.be/LDS1ll93P-s)

## Socket.io
- *"Socket.IO is a JavaScript library for real-time web applications. It enables real-time, bidirectional communication between a client and a server over a single connection. It provides a WebSockets-based API for bidirectional communication between a client and a server, as well as a fallback mechanism for older browsers that do not support WebSockets. This makes it easy to build real-time applications, such as chat apps or online games, without having to worry about the underlying communication mechanisms."* - ChatGPT
- [Socket.io Documentation](https://socket.io/docs/v4/)

## Jest
- *"Jest is a JavaScript testing framework developed by Facebook. It is a popular and widely used testing framework for JavaScript, particularly for React applications. Jest provides a comprehensive set of testing features such as automatic mocking, code coverage reports, and snapshot testing. Jest makes it easy to write and run tests for your JavaScript code, whether that's for your React components, your backend code, or your utility functions. It also has a fast and powerful testing engine that can run your tests in parallel, making it easy to run many tests quickly. Additionally, Jest provides a simple and intuitive API that makes it easy to write tests and assert the expected behavior of your code. Whether you are building a small application or a large, complex system, Jest can help you write tests that are fast, reliable, and easy to maintain."* - ChatGPT
- [Jest.js Documentation](https://jestjs.io/docs/getting-started)

## Render
- *"Render is a cloud-based platform that provides a comprehensive solution for web hosting, website building, and web design. It offers features such as automatic scaling, easy deployment, and automatic backups to make it easier for developers and designers to build, launch, and manage their web projects. Additionally, Render also provides seamless integration with other tools and services, making it a one-stop solution for all web development needs."* - ChatGPT
- [Render: Deploy Next App as Node Server](https://render.com/docs/deploy-nextjs-app)

#
# Git Procedures & Workflow


![Image](https://user-images.githubusercontent.com/114496707/210635635-783dbe27-f1ef-4052-bbed-03a03353038e.png)


**Master Branch** - production level branch of the repo (main)

**Dev-Branch** - an “alternate timeline” of the main (master) branch, development-level branch where new features can be implemented into the dev environment

**Feature Branch** - an “alternate timeline” of the Develop branch, useful for creating new features without breaking the dev repo

**Branch Management** - only one person should update the master and dev branch

--------------------------------------------------------------------------------------

**Create New Feature Branch (LOCALLY)**

- git checkout -b [feature-name] (CREATES BRANCH LOCALLY)

**Push Feature Branch to Repo (ONLY WHEN FEATURE IS DONE)**

- git add .
- git commit -m “[message]”
- git push -u origin [feature-branch] (PUSHES BRANCH TO REPO)

**Pull Most Recent Branch Changes From Repo**

- git checkout [branch] (SWITCH TO BRANCH)
- git pull origin [branch]

**Update feature branch with dev branch changes**

- git checkout dev (SWITCH TO DEV BRANCH)
- git pull (UPDATE DEV WITH MOST RECENT REPO CHANGES)
- git checkout [feature-branch-name] (SWITCH TO FEAT. BRANCH)
- git merge dev (MERGE REPOS)


**Delete branch remotely**

- git push origin -d [branch name]

**Delete branch locally**

- git branch -d [branch name]

**See all branches (local and remote)**

- git branch -a

**Code Review**

- Readability
- Dependencies
- Review Happens Before Integration/Release
- Code styling, I.E. functional es6 components
- Testing

**Show Git Commit Log**

- “git log” (from branch of choice)
- “git log --oneline --graph” (alternate log view)
- In vim mode: “i” to edit message, then “esc”
- In vim mode: “:q!” + ENTER (quite and write)
- Exit vim mode (CNTRL + z) or (q)



**Reset Branch to Remote Origin or Pull Remote Repo that Doesn't exist locally**

- git reset --hard origin/[branch-name]


--------------------------------------------------------------------------------------

[Git Reset and Revert Commands](https://www.youtube.com/watch?v=ipav1TCV8BI)

