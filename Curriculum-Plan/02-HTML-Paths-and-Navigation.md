## Module 2: Paths and Navigation

## Videos

Touch on the following:

- How to set a relative path
  - by the current file location
    - half-step
    - full-step
  - by the location from the project root
- How to set the in-page navigation between page sections
- How can Google Chrome Elements Inspector help to debug HTML

## Learning objectives

- Connect multiple css files with relative paths
- Connect a js file with a relative path
- Add an image located in the nested folder with a relative path
- Add an image located in the upper level folder with a relative path
- Add a link to a file in the nested folder with a relative path
- Add a link to the file in the upper level folder with a relative path
- Add a link to switch the page view position to a section of the page

## Assignment

Fix the image gallery.

### Introduction

In this assignment you are going to fix the buggy paths to make the image gallery work as it should. Pretty much all the paths are set incorrectly in this project. Can you fix them all?

Make sure to watch the [INTRO VIDEO]() before you start.

### Standard requirements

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

### Specific requirements

- [ ] Do NOT replace/remove the images, page files, and folders to reach the goals of this assignment!

#### For the index.html

- [ ] Fix the path for the main.css file
- [ ] Fix the path for the secondary.css file
- [ ] Fix the path to image3.png file to let the image show up
- [ ] Fix the path to image4.png file to let the image show up
- [ ] Fix the path to the image-page-1 detail page link ("see details" anchor element)
- [ ] Fix the path to the image-page-3 detail page link ("see details" anchor element)
- [ ] Fix the path to the script.js file
- [ ] Set the proper path for the "About the gallery" link to make it move to the "About" section of the current page.

#### For the image1.html

- [ ] Fix the path for the img element to let the image1.png show up
- [ ] Fix the path to the index.html page for the "Back to main" anchor element
- [ ] Fix the path to the image-page-2.html page for the "Next" anchor element

#### For the image2.html

- [ ] Fix the path for the img element to let the image2.png show up
- [ ] Fix the path to the image-page-1.html page for the "Previous" anchor element
- [ ] Fix the path to the image-page-3.html page for the "Next" anchor element

#### For the image3.html

- [ ] Fix the path for the img element to let the image3.png show up
- [ ] Fix the path to the image-page-2.html page for the "Previous" anchor element
- [ ] Fix the path to the image-page-4.html page for the "Next" anchor element

#### For the image4.html

- [ ] Fix the path for the img element to let the image4.png show up
- [ ] Fix the path to the image-page-2.html page for the "Previous" anchor element
- [ ] Fix the path to the index.html page for the "Back to main" anchor element

[Assignment repo]()