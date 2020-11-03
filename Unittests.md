Run test with `yarn test`

# General Structure
- Tests are always called by `Componentname.test.js`
- the global file `setupTests.js` is run at the beginning of the a testrun
- `beforEach()` and `afterEach()` are run before or after each individual test

# Components

## Workflow

- test the functionality (if it does what it is supposed to, what happens for border cases...)
  - create snapshots for that purpose
  - test if the internal state of the component changes as expected (always from the outside. Dont test the state directly!)
  - only test the specific component. If possible mock as many relying components as possible without changing the functionality of the tested component or use shallow
  - mock api calls
- test if there exists some kind of typecheck for the input parameter (e.g. propTypes)

## Render vs Shallow

### [Shallow](https://reactjs.org/docs/shallow-renderer.html)

- only renders a component one level deep -> no worrying about the behaviour of child components

### [Render](https://reactjs.org/docs/test-renderer.html)
``` javascript
const component = TestRenderer.create(
    <Component property1={argument1} property2={argument2} />
)
```
- renders everything which is depended on the rendered 

## Mocking

components are mocked by calling 

``` javascript
jest.mock("path/to/component", () => (props) => {
    <div>
        {props.argument}
    </div>
} 
```

## Snapshots

- to create a snapshot run `expect(componentAsJson).toMatchSnapshot()`
- a snapshot is automatically created when a snapshot test is run the first time. The snapshot is placed under the folder __snapshot__ in the same directory
- update snapshots with `yarn test --updateSnapshot` or interactively in watch mode by pressing u or i
-its also possible to compare to inlinesnapshots `expect(componentAsJson).toMatchInlineSnapshot();`
- the next time you run yarn test the component tree will be evaluated and written as argument to `toMatchInlineSnapshot(componentTree)`
# React Component Testing 
see: https://reactjs.org/docs/testing.html
# Redux
see: https://redux.js.org/recipes/writing-tests


todo:: redux
todo:: id testing >.>