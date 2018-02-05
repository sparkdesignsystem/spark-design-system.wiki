The first draft of an official testing / refactor plan (for each pattern):

## Pattern Validation
1. Define all common restriction edge cases. 
2. Create an instance of the pattern representing the edges of each restriction and combinations of restrictions where necessary.
3. Refactor / Code Review / Write Sass / Javascript (ES6) where needed.

Once the instances of the pattern are written and smoke tested in the test suite, perform:

## Browser Testing
### Supported Web Browsers (current version / one prior)
1. Internet Explorer 11
2. Google Chrome (64 / 63)
3. Edge (41 / 40)
4. Firefox (58/57)
5. Safari (11/10)

## Mobile Testing
1. At least one Apple device
2. At least one Android device

## Responsive Web Design
1. Patterns must be functional at a minimum width of 320px.
2. Patterns must be functional at a minimum height of 320px.
3. Patterns spread to fill their containers.

## Accessibility
1. Patterns must be functional using Safari and Mac Voice Over
2. Pattern must be functional using only a Keyboard
3. Patterns must manage user focus appropriately, when necessary.
4. Patterns must pass browser-based a11y testing suites (Axe, WAV, etc)

## Performance
1. Patterns must remain under 60fps when changing the DOM.

## Unit Testing
1. Any supplied Javascript must be unit tested. 