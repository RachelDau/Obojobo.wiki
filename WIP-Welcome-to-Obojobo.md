# Welcome to Obojobo!

If you are reading this you are likley a new developer joining our project. Obojobo can be alot up front but we are excited you are joining us and hope this can make the transition smooth. 
Checkout the Project Repository [Obojobo](https://github.com/ucfopen/Obojobo)
[Webpage Intro](https://obojobo.ucf.edu/index.html)
## Setting up
Before you can start working you need to set up your environment
[Setting up a Developer Environment](https://github.com/ucfopen/Obojobo/wiki/Setting-up-a-developer-environment)

Additionally, some extras that may help you to install are
* [React Developer Tools](https://react.dev/learn/react-developer-tools)
* Code Spell Checking VS Extension
* Live Share VS Extentsion

## Starting up 
Info about staring the project up can be found on the [Obojobo](https://github.com/ucfopen/Obojobo) read me
Once the database is ready to go and you have starting running `yarn dev` obojobo can usually be found at local host `https://127.0.0.1:8080/dev`

<iframe width="560" height="315" src="https://www.youtube.com/embed/CnC3Dnfb48U" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

[![image](https://user-images.githubusercontent.com/112724541/227216358-d0707067-0b09-4269-9b3d-fc656e40426f.png)] (https://www.youtube.com/watch?v=CnC3Dnfb48U)

## Navigating Obojobo
Obojobo is a lot of files, heres a few resources to help you find what you need
![Obojobo Architecture](https://user-images.githubusercontent.com/73479/118989994-81bb7380-b950-11eb-8632-a94ae3704827.png)
Most everything will be in ObojoboNext / packages / app , unless you are fixing an obonode

Checkout this navigation glossary for a more specific breakdown of terms and functions [Glossary ](https://github.com/ucfopen/Obojobo/wiki/WIP:-Glossary:-Terms-and-Functions)

## Your First Test Issue
The first issue new developers are assigned is this training issue [Red Alert](https://github.com/ucfopen/Obojobo/issues/89)

If you get stuck here is a outdated but still helpful guide through the issue [Walkthrough of the Training Issue](https://github.com/ucfopen/Obojobo/wiki/UCF:-Walkthrough-of-the-Training-Issue)

## Fixing Issues
1. Assign Yourself the Issue on Github
2. Navigate Obojobo and find where the relevant code is
3. Make your edits
4. Test those edits and write unit tests if needed `yarn test`
5. Open a PR and wait for others to review


### Unit Tests
It is import to write unit tests in jests for anything you added to the code

Keep in mind the [Developer Code Style Guide](https://github.com/ucfopen/Obojobo/wiki/Developer-Code-Style-Guide) when writing and editing code.

## Reviewing Other PRs
1. Add the user as remote if not added before 
2. Fetch that remote and checkout the branch in question
3. Review and test the code locally
4. Leave feedback in the comments on Github and either approve or reject the PR

## Terminology & Tools
As a new developer theres alot of words out there you may not have heard before. Please add new ones to this list as you learn more.

### Terms
* Obojobo
* Repository - this is where the obojobo dashboard code and such is located
* Obonode - 
* Oboeditor - when you edit a module you open it up in the oboeditor
* Obochunks - things like text, videos, equation etc that one adds to a modudle using the plus button in the oboeditor
* PR - Pull Request
* VS - Visual Studio

### Tools
* 	React Js: [Component based JS library used to make Obojobo](https://reactjs.org/)
*	Git
*	github
*	styleLint https://stylelint.io/ css linter
*	eslint https://eslint.org/ js linter
*	[Json](https://www.json.org/json-en.html): Json
*	Jest https://jestjs.io/ javascript testing
*	Yarn https://yarnpkg.com/
*	Slate js https://docs.slatejs.org/
*	Postico  https://eggerapps.at/postico/v1.php
*	Embedded sql
*	Prettier https://prettier.io/
*	Npm: https://www.npmjs.com/
*	Docker: [database](https://www.docker.com/resources/what-container/)
*	Express: [wrapper for node.js to simplify it](https://expressjs.com/)
*	Node.js https://nodejs.org/en/