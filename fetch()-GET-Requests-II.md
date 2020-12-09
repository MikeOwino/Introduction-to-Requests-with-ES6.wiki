# **fetch() GET Requests II**

We are going to reconstruct the boilerplate code necessary to create a GET request using the fetch() function step-by-step.

Feel free to refer to the fetch() GET diagram at any point while completing this exercise:

[fetch() GET diagram](https://content.codecademy.com/courses/intermediate-javascript-requests/diagrams/fetch%20GET%20diagram.svg)


* First, call the fetch() function and pass it this URL as a string:

* https://api-to-call.com/endpoint
* This first argument determines the endpoint of the request.

* Checkpoint 2 Passed

* Hint
* You do not have to save this call to any variable. The syntax will look like:

* fetch('https://api-to-call.com/endpoint');
* 2.
* Chain a .then() method to the end of the fetch() function and pass it the success callback arrow function as its first argument. The success callback function takes one parameter, response.

* .then() will fire only after the promise status of fetch() has been resolved.

* Checkpoint 3 Passed

* Hint
* The syntax for chaining a .then() looks like:

* fetch('https://api-to-call.com/endpoint').then(response => {});
* The callback function will be called with the response once one is received.

* 3.
* Inside of the response callback function, check the ok property of response inside of a conditional statement. In the code block of the conditional statement, return response.json().

* The reason we’re testing the ok property of the response object is that it will be a Boolean value. If there were no errors response.ok will be true and then your code will return response.json().

* Checkpoint 4 Passed

* Hint
* Your code will look like:

* fetch('https://api-to-call.com/endpoint').then(response => {
*   if (response.ok) {
*    return response.json();
*   }
* });
* 4.
* Below the curly braces of the conditional statement, create a new error with this code:

* throw new Error('Request failed!');
* Your code will throw this error when response.ok is falsy.

* Checkpoint 5 Passed

* Hint
* Your code will look like:

* fetch('https://api-to-call.com/endpoint').then(response => {
*   // Conditional statement for `response.ok`
*   throw new Error('Request failed!');
* });
* 5.
* Add a second argument to .then(), it will be an arrow function that will handle our failures. Separate the first callback function from the second with a comma. The second callback function takes a single parameter, networkError.

* In the code block of the second callback function, log networkError.message to the console.

* If we could not reach the endpoint at all, e.g., the server is down, then we would get this networkError.


* Hint
* Your complete code will look like:

* fetch('https://api-to-call.com/endpoint').then(response => {
*   // Code to handle a successful response
* }, networkError => {
*   console.log(networkError.message);
* })
* 6.
* Chain another .then() method to the end of the first .then() method.

* Pass the new .then() method a callback function that takes jsonResponse as its parameter and return jsonResponse.

* The second .then()‘s success callback won’t run until the previous .then() method has finished running. It will also not run if there was an error was thrown previously.


* Hint
* Your complete code will look like:

* fetch('https://api-to-call.com/endpoint').then(response => {
*   // Code to handle a successful response
* }, networkError => {
*   // Code to handle a network error
* }).then(jsonResponse => {
*   return jsonResponse;
* })

# **CODE**


1. fetch('https://api-to-call.com/endpoint').then(response => {
1.   if (response.ok) {
1.     return response.json();
1.   }
1.   throw new Error('Request failed!');
1. }, networkError => {
1.   console.log(networkError.message);
1. }).then(jsonResponse => {
1.   return jsonResponse;
1. });
