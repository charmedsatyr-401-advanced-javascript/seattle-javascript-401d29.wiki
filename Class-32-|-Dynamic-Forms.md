### Forms
Forms are how users interact with your app. They are ubiquitous in modern applications.

##### Controlled Component vs. Uncontrolled Component
React offers a stateful, reactive approach to building forms.
* With controlled components, each input element gets a dumb component of its own that receives a callback that is triggered on events.
* Uncontrolled components allow the data to be stored inside the state of the form elements like `input` or `textarea`, as it is in HTML5 forms.

When making forms, make sure to organize your components into reusable code! You can pass props to customize further.

##### Form Design
Remember... good form design is a big deal, potentially worth millions in revenue to a company! You should make your form look simple to a user. Don't require them to think about what they're supposed to enter next... just grab the output of their muscle memory.