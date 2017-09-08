# Application Coding Standards

The purpose of our application coding standards is to improve readability and therefore maintainability of the code base. As a rule we follow a minimalistic approach to standards. We want to implement only the minimum set of standards necessary to achieving the twin goals of readability and maintainability.

## Style

devGaido follows the AirBnB style guide and is enforced by ESLint. Members of the development team may choose the editor/IDE of their choice, but the use of ESLint is required.

## Comments

The purpose of comments are to provide the maintainer with information about what the code is to accomplish and, if needed, how it is doing it. The code should be written in a clear and concise manner so the need for comments are the exception rather than the norm.

When comments are required they take the following forms:

- File comments at the top of a file that explain it's purpose. These are generally used in code files including `.js`, `.jsx`, `.html`, `.css`, and `.styl` files. For example, 
```
/**
 * Core Paths Model
 *
 * This module contains functions which manipulate the curriculum JSON files to 
 * implement model layer functionality for the application.
 */
```
- Function comments at the start of function definitions typically define the purpose of the function, the algorithm it uses, and its input parameters and return value. Function comments must follow JSDoc conventions. If a function requires this level of documentation, due to their nature the purpose and algorithm will almost always be present. However, the parameter and return documentation are only specified if absolutely necessary. For example,
```
/**
 * Retrieve the array of attribute names and types.
 *
 * @returns {String[]} pathAttributes - Array of expected attribute names and types
 */
const getExpectedAttributes = () => pathAttributes;
```
- Inline code comments document groups of statements whose purpose or implementation may not be intuitively obvious to the maintainer. For example,
```
  } else if (!retryInProgress) {
    // Display the failed lessons and then retry screenshot generation using a
    // longer rendering delay interval
    if (errors.length > 0) {
      retryInProgress = true;
      . . .
      generateShots(retryLessonIds, LONG_RENDER_DELAY);
      . . .
```