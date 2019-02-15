# Dynamic Forms

Form ideas:

There are multiple ways of structuring forms.

One way is as follows:

This is called using controlled components. A container component, that connects to many input fields. The input fields are given functions as props, so they they can update state in the container component. The container component runs the show, and essentially harvests data from the sub components, since these components don't store state, and just pass data back, they're called dumb components.

Another way is as follows:

This way is called using uncontrolled components. It involves having the actual input field store its own state. It might look something like this:

```js
render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
```
Which seems a little bit like magic.

See more here: 
![here](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)

> Here, the <input> component is responsible for storing its state. The ref attribute creates a reference to the DOM node accessible and you can pull this value when you need it — when you're about to submit the form in the example.

The React canon says to use controlled components for forms.

The rest of composing forms isn't any more complicated than assembling the dumb components, sending them a function to change the container's state, and pushing to master. 😉



