# Module 5: CSS Content box model, backgrounds and positioning

## Videos

Touch on the following

- Measurement units in CSS
  - Absolute length units
    - px
    - pt
  - Relative length units
    - em
    - rem
    - vh
    - vw
  - Percentages
  - Calculation of a value
    - calc()
    - auto
- Content box model
  - Content (width & height)
  - Border
  - Padding
  - Margin
  - Directions and rule names short vs long versions
    - top, right, bottom, left
    - Padding and margin values
      - single value
      - two values
      - three values
  - box-sizing
    - content-box vs border-box
- Box backgrounds
  - Solid color
  - Gradients
  - Image (url)
    - Image background alignment
  - Shapes
    - SVG (path and fill) - soft touch on
    - clip-path
  - Background transformation
    - opacity, transparency
    - background blur filter
- Default position value of an HTML element
- Positioning CSS properties
  - Relative
  - Absolute
  - Fixed
  - Sticky

## Learning objectives

- Add a box of width and height (with absolute, relative and percentage units)
- Add a box that takes full viewport height and width
- Calculate the value of a box to fit the width of a parent
- Center an element within it's parent's width
- Add padding to a box to keep/resize the content's width
- Utilize all types of values for the padding and margin CSS rules
- Utilize both long and short padding/margin CSS rule syntax
- Add a border with thickness, style and color
- Add a solid color background
- Add a linear and radial gradient backgrounds to a box
- Add background as an image
- Position the image background
- Add backgrounds with effects:
  - shaped (clip-path, SVG paths)
  - with transparency (opacity, pseudo elements)
  - with blur (glassmorphism, filters)
- Position an element:
  - relatively to it's static position
  - absolutely to html
  - absolutely to a parent element
  - fixed to the viewport dimensions
  - sticky to a box (container)

## Assignment

Fancy Robot

### Introduction

In this assignment your goal is to create a fancy robot face, with face parts (face shape, eyes, nose, ears and mouth) of different sizes, shapes, backgrounds and positioning!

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

### Specific requirements

<!-- Under construction -->

## Assignment: Guess CSS (Positioning)

### Specific requirements

- [ ] Open the game web page: [GUESS-CSS](https://www.guess-css.app/select)
- [ ] Make sure the "Position" is the only one selected
- [ ] Apply and start the game to complete at least 10 missions
- [ ] Submit the screenshot of your score (must have at least 10 correct guesses)
