## Obtaining the source code
Visit [our GitHub repository](https://github.com/kalettuce/TeamUp) and clone it in your terminal using `git clone https://github.com/kalettuce/TeamUp`.

## Directory layout
Our repository has a basic structure with the generic files stored in the top-level directory and all of the major files contained in the team-up directory. Any new React components should be created in the `components/`directory where `components/pages` are the web pages of the app, `components/containers` stores stateful components, and `components/presentation` stores stateless components that accept data as props.

* TeamUp/ (top level directory)
    * team-up-app/ (React app)
        * public/ (stores public files for when the website is deployed)
        * src/ (stores source code)
            * components/ (stores app components)
                * pages/
                * containers/
                * presentation/
            * utils/ (stores utility functions)

## Build
To build the components, your system needs to have the latest version of [npm](https://www.npmjs.com), [Node.js](https://nodejs.org/en/). On top of that, you’ll system also needs to be able to execute run a bash terminal and has installed the following [npm modules](https://docs.npmjs.com/packages-and-modules):
- @material-ui/core
- @material-ui/icons
- @material-ui/lab
- @testing-library/jest-dom
- @testing-library/react
- @testing-library/user-event
- bootstrap
- firebase
- fuse.js
- jest
- react
- react-bootstrap
- react-router-dom

1. From the parent directory, navigate to the `team-up-app/` directory using `cd team-up-app`.
2. Run `npm install` to install dependencies.
3. To test and build the app, run the script `test_and_build.sh` with bash.
* On Mac, Linux or WSL you can run the command `./test_and_build.sh`.
* On Windows Command Prompt, you can use `bash test_and_build.sh`.
This script is equivalent to `npm run test` followed by `npm run build`.


## Testing
1. From the parent directory, navigate to the `team-up-app/` directory using `cd team-up-app`.
2. Run `npm run test`. Tests are located in files with names that follow the pattern `*.test.js`.

### How to add new tests
For testing, the [Jest](https://jestjs.io) testing framework is currently in place. For each React component to be tested, the tests should be written in the file named `*.test.js` where `*` matches the component name and `*.js` matches the JavaScript file that defines that component. For the testing code, we require that all individual tests are properly named using Jest conventions.

## How to build a release of the software
After building the software, run `firebase emulators:start` to run the website on your local machine. Please ensure that everything works as expected. Then, commit your changes to a new branch in the GitHub repository with an informative message and submit a pull request to merge it into the master branch. Once your commit is approved, a new version of the app with your changes will be automatically deployed using GitHub actions, which you can track the CI progress (here)[https://github.com/kalettuce/TeamUp/actions].
