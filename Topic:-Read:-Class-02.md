For: Read -
inheritance
ydkjs - objects
eloquent js - functional programming
functional programming in js - fcc

Functional Programming - the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects
Monad - classes or constructor functions that store some data and implements “map”, “ap”, “of” and “chain” methods that do something with the stored data as per spec.

Challenges of FP - 
1. How can we handle if-else condition?
2. How can we handle Null Exceptions?
3. How to ensure functions are truly “reusable” and can be reused anywhere?
4. How to ensure the data we pass to it is unchanged so that we can reuse the data elsewhere?
5. If a function is taking multiple values but chaining can only pass a single value, how can we still make it part of a chain?

Functor - Any class (or construction function) or a datatype that stores a value and implements “map” method (e.g. 
Abstraction - Speaking in an understood language that deals with bigger concepts, to express things in a much shorter/clearer way (in code)
Delegate Prototypes - an object that serves as a base for another object
Concatenative inheritance - the process of copying the properties from one object to another, without retaining a reference between the two objects
Objects come in two forms: the declarative (literal) form, and the constructed form -- the only difference really is that you can add one or more key/value pairs to the literal declaration, whereas with constructed-form objects, you must add the properties one-by-one.

//declarative 
var myObj = {
	key: value
	// ...
};

Or 

//constructed 
var myObj = new Object();
myObj.key = value;

