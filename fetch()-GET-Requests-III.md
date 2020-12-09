#**fetch() GET Requests III**

In the previous exercise, you wrote the boilerplate code for a GET request using fetch() and .then(). In this exercise, you’re going to use that code and manipulate it to access the Datamuse API and render information in the browser.

If the request is successful, you’ll get back an array of words that sound like the word you typed into the input field.

You may get some errors as you complete each step. This is because sometimes we’ve split a single step into one or more steps to make it easier to follow. By the end, you should be receiving no errors.

* 1.
* At the top of main.js, create a const called url. Assign url to the following URL as a string:

* https://api.datamuse.com/words

* Hint
* Wrap the URL in quotes, this will be the URL of the API that you will be accessing.

* 2.
* Below url, create another const and call it queryParams. Assign it a value of '?sl='

* queryParams will be the start of your query string and will narrow your search to words that sounds like your word.

* 3.
* Inside the getSuggestions() function, create a const called wordQuery and assign it inputField.value.

* You’ll need wordQuery to store the value of what is being typed into the input field.

* You will be working inside getSuggestions() for the remainder of this exercise.


* Hint
* Remember to write your line of code inside the code block for getSuggestions().

* 4.
* Now it’s time to add a query string to the URL with all the necessary parameters.

* Create another const called endpoint, assign it value of a string that is url, queryParams, and wordQuery concatenated in that order.


* Hint
* Make sure you’re still in the code block of getSuggestions(). You have a couple of ways to concatenate a string:

* const word1 = 'hello'
* const word2 = 'world!'
*  
* console.log(word1 + ' ' + word2) // 'hello world!'
* // You can also interpolate it using a template literal, but remember to use backticks! 
* console.log(`${word1} ${word2}`) // ‘hello world!’
* 5.
* Call the fetch() function and pass in endpoint as an argument. For this API to work within the provided browser, add {cache: 'no-cache'} as the second argument.


* Hint
* Make sure you’re in the code block of getSuggestions().

* You do not need to save the return value of this function call.

* 6.
* Chain a .then() method to the fetch() function. Pass it a success arrow callback function as an argument. The callback function should take response as its single parameter.


* Hint
* You will use anonymous arrow function as the callback. The syntax will look like:

* fetch(endpoint, {cache: 'no-cache'}).then(response => {})
* 7.
* Inside the success callback function, create a conditional statement that checks if the ok property of the response object evaluates to a truthy value. If so, call the function renderJsonResponse() and pass in response as an argument. Then, run your code.

* Then type in a word to and click the submit button to view the JSON that came back. The status of the promise return from fetch() will be resolved.

* The code for renderJsonResponse() can be viewed at public/helperFunctions.js.


* Hint
* Use an if conditional statement to check response.ok. Then inside the if conditional statement, call renderJsonResponse(response).

* 8.
* Delete renderJsonResponse(response) and replace it with return response.json().

* By returning response.json(), the next function that is .then() chained to it will receive a Promise with JSON data.

* 9.
* Below the condition’s code block, add this code to raise an exception if the request failed: throw new Error('Request failed!');


* Hint
* This line of code is not part of the conditional statement to check response.ok. It goes under that block of code but still inside the .then() callback, e.g.:

* // Previous code
* if(response.ok){
*   return response.json()
* }
* throw new Error('Request failed!');
* 10.
* Separate the success callback function and the error callback function with a comma. The error callback function will also be an arrow function that takes one parameter, networkError. In the code block of the arrow function, log networkError.message to the console.


* Hint
* The syntax will look like:

* .then((response) => {
*   // Previous code
* },(networkError) => {
*   // code goes here
* });


# **CODE**
## main.js

* // Information to reach API
* const url = 'https://api.datamuse.com/words';
* const queryParams = '?sl=';

* // Selects page elements
* const inputField = document.querySelector('#input');
* const submit = document.querySelector('#submit');
* const responseField = document.querySelector('#responseField');

* // AJAX function
* const getSuggestions = () => {
*   const wordQuery = inputField.value;
*   const endpoint = `${url}${queryParams}${wordQuery}`;
*   
*   fetch(endpoint, {cache: 'no-cache'}).then(response => {
*     if (response.ok) {
*       return response.json();
*     }
*     throw new Error('Request failed!');
*   }, networkError => {
*     console.log(networkError.message)
*   })
* }

* // Clears previous results and display results to webpage
* const displaySuggestions = (event) => {
*   event.preventDefault();
*   while(responseField.firstChild){
*     responseField.removeChild(responseField.firstChild);
*   }
*   getSuggestions();
* };

* submit.addEventListener('click', displaySuggestions);

## helperFunction.js

* // Formats response to look presentable on webpage
* const renderResponse = (res) => {
*   // Handles if res is falsey
*   if(!res){
*     console.log(res.status);
*   }
*   // In case res comes back as a blank array
*   if(!res.length){
*     responseField.innerHTML = "<p>Try again!</p><p>There were no suggestions found!</p>";
*     return;
*   }

*   // Creates an empty array to contain the HTML strings
*   let wordList = [];
*   // Loops through the response and caps off at 10
*   for(let i = 0; i < Math.min(res.length, 10); i++){
*     // creating a list of words
*     wordList.push(`<li>${res[i].word}</li>`);
*   }
*   // Joins the array of HTML strings into one string
*   wordList = wordList.join("");

*   // Manipulates responseField to render the modified response
*   responseField.innerHTML = `<p>You might be interested in:</p><ol>${wordList}</ol>`;
*   return
* }

* // Renders response before it is modified
* const renderRawResponse = (res) => {
*   // Takes the first 10 words from res
*   let trimmedResponse = res.slice(0, 10);
*   // Manipulates responseField to render the unformatted response
*   responseField.innerHTML = `<text>${JSON.stringify(trimmedResponse)}</text>`;
* }

* // Renders the JSON that was returned when the Promise from fetch resolves.
* const renderJsonResponse = (res) => {
*   // Creates an empty object to store the JSON in key-value pairs
*   let rawJson = {};
*   for(let key in res){
*     rawJson[key] = res[key];
*   }
*   // Converts JSON into a string and adding line breaks to make it easier to read
*   rawJson = JSON.stringify(rawJson).replace(/,/g, ", \n");
*   // Manipulates responseField to show the returned JSON.
*   responseField.innerHTML = `<pre>${rawJson}</pre>`;
* }


## index.html

* <!DOCTYPE html>
* <html>
* <head>
*   <meta charset="utf-8">
*   <title>Word Smith</title>
*   <link rel="stylesheet" type="text/css" href="public/style.css" />
*   <link href="https://fonts.googleapis.com/css?family=Source+Sans+Pro|Work+Sans:200,500" rel="stylesheet">
* </head>

* <body>
*   <header>
*     <img src="https://content.codecademy.com/courses/intermediate-javascript-requests/wordsmith_logo.svg" class="logo" />

*   </header>
*   <main id="main">
*     <div class="container">

*       <h1>Enter a Word</h1>

*       <form id="form" autocomplete="off">
*         <input type="text" id="input" value="">
*         <button id="submit">SUBMIT</button>
*       </form>

*       <div id="responseField">

*       </div>

*     </div>
*   </main>
*   <script src='https://code.jquery.com/jquery-3.1.0.min.js'></script>
*   <script src="public/main.js"></script>
*   <script src="public/helperFunctions.js"></script>
* </body>
* </html>

## style.css

* header {
*   text-align: center;
*   background-color: #ef6b68;
*   padding: 10px;
* }

* main {
*   background-color: #ef6b68;
*   height: 900px;
*   text-align: center;
* }

* h1 {
*   height: 38px;
*   font-family: Work Sans, sans-serif;
*   font-size: 32px;
*   font-weight: 200;
*   letter-spacing: 0.6px;
*   text-align: center;
*   color: #1f233e;
*   padding-top: 40px;
*   margin: 0;
* }

* li {
*   text-align: center;
*   margin: 0 25% 0 25%;
* }

* .logo {
*   width: 110px;
*   height: 28px;
*   margin-top: 40px;
*   object-fit: contain;
* }

* .container {
*   width: 400px;
*   margin: auto;
*   text-align: center;
* }

* #input {
*   width: 219px;
*   height: 37px;
*   border-radius: 3.2px;
*   border: solid 0.8px #1f233e;
*   background-color: inherit;
*   display: block;
*   margin: auto;
*   margin-top: 10px;
*   font-family: Source Sans Pro;
*   font-size: 14px;
*   letter-spacing: 0.2px;
*   text-align: center;
*   color: #ffffff;
* }

* #submit {
*   width: 125px;
*   height: 30px;
*   border-radius: 2px;
*   border-color: inherit;
*   background-color: #1f233e;
*   margin-top: 30px;
*   font-family: Work Sans, sans-serif;
*   font-size: 16px;
*   font-weight: 500;
*   letter-spacing: 0.3px;
*   text-align: center;
*   color: #ef6b68;
*   margin-right: -3px;
* }

* #responseField {
*   min-width: 191px;
*   min-height: 120px;
*   background-color: #1f233e;
*   margin: auto;
*   margin-top: 25px;
*   font-family: Source Sans Pro;
*   font-weight: 400;
*   font-size: 14px;
*   letter-spacing: 0.2px;
*   text-align: center;
*   color: #ffffff;
*   overflow-wrap: break-word;
*   overflow: auto;
*   padding: 20px;
* }

* #submit:hover {
*   color: #ffffff;
*   cursor: pointer;
* }

* #submit:active {
*   background-color: #ffffff;
*   border-color: #ffffff;
*   color: #ef6b68;
*   cursor: pointer;
* }

