Read
building forms in react

forms serve as a medium for users to interact with your application
forms can be used for: securely logging in a user, searching/filtering products lists, booking services, building a shopping cart, etc etc

some inputs can span multiple tabs

react gives a stateful approach to building forms, html works differently in react

form data is usually handled by a component rather than the DOM 

a container component goes to sub elements using props/callback

callback function is triggered on events, e.g. the submit button 

the function then pushes the form values into the local state of the component and the data is then said to be controlled by the component

uncontrolled components create input forms, and act like traditional HTML 

input data is stored in the DOM and maintain their own state to be updated when input values change
