Read
react basics recap
props.children
browser router tutorial

A component can only be in one lifecycle stage at a time 

Stages start with mounting and move onto updating - there it stays in updating, until it is removed from "DOM" - then it moves into unmounting and is taken off of the virtual DOM

Typically the class constructor is where you initialize component state 

Updating is triggered every time the props change (or state changes)

You can determine via true/false if a component needs to re-render here

unmounting is the last stage of the lifecycle and it removes elements from the DOM or virtual DOM 

this.props.children is used to display whatever you include between the opening and closing tags when invoking a component

