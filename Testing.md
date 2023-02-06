## "Next Build" test w/ [Jest.js](https://jestjs.io/docs/getting-started)
- Run an "npm install" from root project directory
- Navigate to .env file and uncomment the **DEV Local docker container DB URL**, then comment out the PRODUCTION Render DB URL
- Run "docker-compose up --build"
- CD into the "tests" directory
- Run "npm test" to test if the app will execute a Next Build without failing
