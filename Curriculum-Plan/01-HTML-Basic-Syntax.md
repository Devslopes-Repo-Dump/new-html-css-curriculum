# Module 1: Basic Syntax

## Videos

Touch on the following:

- How to create an HTML file
- What is HTML boilerplate
  - What is DOCTYPE?
  - What is html tag?
  - What is head tag?
    - What is meta tag?
    - What is title tag?
    - What is link tag?
    - What is script tag?
    - What is favicon?
  - What is body tag?
- What is a tag?
  - Regular tag syntax
  - Self-closing tag syntax
  - Attribute syntax
    - Global attributes
    - tag-specific attributes
- Basic HTML Elements
  - Headings
  - Paragraphs
  - Lists
  - Images
    - src attribute (with an absolute value)
    - alt attribute
    - width attribute
    - height attribute
  - Anchors
    - href attribute
    - target attribute
  - Tables
    - Table rows (tr)
    - Table header cells (th)
    - Table data cells (td)
    - Optional table markup (thead, tbody, tfoot)
  - Text styling tags
    - b (bold) & strong
    - i (italic)
    - u (underlined)
    - s (strike through)

## Learning objectives

- Create an index.html file
- Create the HTML Boilerplate
- Update the document title
- Create basic HTML elements:
  - page heading with the h1 tag
  - image with img tag
    - set the src attribute value with an absolute path
    - set the alt attribute value
  - paragraph of text with the p tag
    - set the id of the p element to be "bio"
  - ordered list with ol tag
  - unordered list with ul tag
  - nested list items with li tag
  - table with table tag
    - set the class of the table element to be "contacts-table"
  - table header cells with th tag
  - table data cells with td tag
  - links with a tag
    - link href attribute with an absolute path
    - link href attribute with an email
    - link target attribute to open the link in a new tab
  - add an id global attribute to an HTML element
  - add a class global attribute to an HTML element
- Run tests and read test results

## Assignment

Jon Doe's resume

### Introduction

In this activity, you will create a basic resume webpage using HTML. This activity will demonstrate that by understanding the fundamentals of HTML, you can construct actual web pages!

To preview your created app, simply click the "Go Live" button found in the VSCODE status bar. This will open your webpage in your browser.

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

- [ ] Create an html file with the name of "index" in the root of the project
- [ ] Add HTML Boilerplate to the document
- [ ] Set the document title to be "Jon Doe's resume"
- [ ] Set the page heading to be "Jon Doe: a talented Frontend developer"
- [ ] Add an image of a fake person
  - [Use this image](https://randomuser.me/api/portraits/men/59.jpg)
  - Set alt tag value to be the same to the page heading
  - Set the width to be 200px
  - Set the height to be 200px
- [ ] Add a paragraph of text (50 words at least) as the Joh Doe's bio (feel free to use emmet generate the text)
- [ ] Add the section heading "My Skills" with h2 tag
- [ ] Add the ORDERED list and add 6 skill names as items into it. (Feel free to use the devslopes website to get the real skills name or use some random)
- [ ] Add the section heading "My Hobbies" with h2 tag
- [ ] Add the UNORDERED list of 4 hobbies
- [ ] Add the section heading "My Socials Table" with h2 tag
- [ ] Add the table of 2 columns. The first column is a table header cell with the contact service name. The second column is for the value.
  - [ ] Add Discord to the table
    - Use your discord's real as a value
  - [ ] Add LinkedIn to the table
    - Use linkedIn's real username as a value
    - Make the value to be a link to your LinkedIn profile page
    - Make the link to open in a new tab
  - [ ] Add Email to the table
    - Use your real email as the value
    - Make it to be a link that starts the email app.
  - [ ] Add Github to the table
    - Use your real github username as a value
    - Make it to be a link that leads to your github profile
    - Make it open in a new browser window.

[Assignment repo](https://github.com/devslopes/html-jon-doe-resume-solved/tree/master)
