1- **App** component
  * The **App** component is going to be your stateful parent component. Initialize its state in the constructor with three properties: `total`, `next` and `operation`, just like in your `calculate.js` module. By default, they should all be set to `null`.
  * Implement the `handleClick` function which takes `buttonName` as an argument and changes the state based on the result of the `calculate` function.
  * Pass the `total` or `next` value to `Display` to display the current result.
  * Pass `handleClick` as a `clickHandler` property to `ButtonPanel`

2- **ButtonPanel**
  * Implement the `handleClick` function which takes `buttonName` as an argument and returns `clickHandler` from `props`.
  * Pass the `clickHandler` property to each button in the panel.

3- **Button**
  * Implement the `handleClick` function which takes `buttonName` as an argument and returns `clickHandler` from `props`.
  * Use the `onClick` event to attach the `handleClick` event to the button.
  * Documentation: https://reactjs.org/docs/events.html#mouse-events
