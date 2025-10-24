# Module 3: Basic Syntax and CSS Selectors

## Videos

Touch on the following:

- Basic syntax of CSS
- CSS Selectors
  - Basic selectors
    - Tag name
    - Id
    - Class
    - Attribute and it’s value
    - Universal selector
  - Compound Selectors
  - CSS Combinators
    - Descendant
    - Child
    - General
    - Adjacent sibling  
- How can Google Chrome Styles Inspector help to debug CSS
  - Inspect the default and custom styles of HTML Elements

## Learning objectives

- Select HTML element in CSS by tag
- Select HTML element in CSS by id
- Select HTML element in CSS by class name
- Select HTML element in CSS by an attribute an it's value
- Select all elements from the HTML document in CSS
- Utilize the Compound Selector to specify an HTML element to be selected
- Utilize the Descendant Combinator
- Utilize the Child Combinator
- Utilize the General Sibling Combinator
- Utilize the Adjacent Sibling Combinator
- Debug CSS syntax issues

## Assignment: CSS Diner Game

### Introduction for Assignment One

In this assignment, your goal is to successfully complete the "CSS Diner" game to demonstrate your expertise in selecting HTML elements using CSS!

### Standard requirements

- [ ] Open the "CSS DINER" game in your browser: [GAME LINK](https://flukeout.github.io/)
- [ ] Complete the game and submit a screenshot wil the list of all levels marked as completed

## Assignment: Debug CSS syntax

### Introduction for Assignment Two

Fix all the CSS syntax issues you find in the connected CSS file to make the project match the mockup

### Standard Requirements

- [ ] Download the zipped project file, and extract it
- [ ] Move the extracted folder into the project's storage and open the project in VSCode using the terminal
- [ ] Initialize playwright and install project packages
  - [ ] Use `npm i` to install packages
  - [ ] Use `npx playwright install chromium` to install the browser environment for testing
  - [ ] Use `npx playwright install-deps` to install test environment dependencies
- [ ] All the tasks of the "Specific requirements" section MUST be solved
- [ ] All the tests MUST pass. Fix the errors in case they don't BEFORE you submit (acceptance criteria)
  - [ ] Run the Live Server with the "Go live" button in the VSCode status bar
  - [ ] Use `npx playwright test` to run test in the terminal
  - [ ] Use `npx playwright test --ui` to run the tests with GUI
  - [ ] Use `npx playwright show-report` to see the latest report in the browser
- [ ] VSCode IDE MUST have 0 problems listed
- [ ] The code MUST be formatted with Prettier
- [ ] Compress (zip) the project folder and submit it through the assignment form, when finished.

### Specific Requirements

- [ ] Fix all the syntax issues in the file to make the project look exactly as the given mockup

## Additional practice

- [Guess CSS](https://www.guess-css.app/select)
  - [ ] Make sure the "Selectors" is the only one selected
  - [ ] Apply and start the game to complete at least 15 missions
