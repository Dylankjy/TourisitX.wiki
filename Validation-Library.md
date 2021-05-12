# Validation Library for Formidable

Formidable-validator is a Class Validator for the Formidable form module

- Supports chaining
- Supports Fields and Files validation







## Methods

> Note that you can chain these validation operations
>
> For Example:
>
> ***exists().isLength({min: 3}).getResult()***

```
// Initialize the Validator by passing the req.fields object
const v = new Validator(req.fields)
```

- `Initialize(options)`: Initialize the Validator Field for a specific field

  Options:

  - **name**: Name of the req.field to validate
  - **errorMessage**: Error Message to return in the JSON result if validation fails

  ```
  v.Initialize({
  	name: 'Title', 
  	errorMessage: 'Please enter a valid Title (Min 5 chars)' 
  })
  ```



- `exists()`: Checks for empty fields; Ensures that there is data in a field (No empty response)

  ``` 
  v.exists()
  ```



- `isLength(options)`: Checks the length of a **string** (Can specify the "min", "max", or both)

  Options:

  - **min**: The minimum string length
  - **max**: The maximum string length

  ```js
  v.isLength({
  	min: 2, 
  	max: 4  
  })
  ```



- `isValue(options)`: Checks if the **numerical** value is within a given range 

  Options:

  - **min**: The minimum numerical value
  - **max**: The maximum numerical value

  ```javascript
  v.isValue({
  	min: 2,
  	max: 4  
  })
  ```



- `getResult(option)`: Returns the result of the validation

  - If Validation is Successful:

    > Returns a null object

  - If Validation is Unsuccessful

    > Returns a JSON object
    >
    > {
    >
    > ​	"result": false,
    >
    > ​	"msg" "Please enter a valid Title (Min 5 chars)"
    >
    > }

  ```javascript
  v.exists().getResult()
  ```







## Usage Guide (Examples)

```javascript
// Import the validation module
const Validator = require('formidable-validator')
```

### To validate req.fields

***

>Assume that the req.fields object is as such --
>
>{
>
>​	"My_Title": "Book Again",
>
>​	"My_Age": 21,
>
>​	"My_Description": "Cat on the Fence"
>
>}

```javascript
// Initialize the validator using the req.fields (From the express formidable form)
const v = new Validator(req.fields)

// Call the Validator class for every field to validate

// To check the "Title" field. Ensure that it is not an empty string, and that it has minimum 5 characters
var titleResult = v.Initialize({ name: 'My_Title', errorMessage: 'Title must be min 5 characters long'})
			.exists().isLength({ min: 5 })
        		.getResult()


// To check the "Age" field. Ensure that it contains a value and has a minimum value of 17 and maximum value of 60
var ageResult = v.Initialize({ name: 'My_Age', errorMessage: 'Age cannot be less than 17'})
			.exists().isValue({ min: 17, max: 60 })
        		.getResult()

// To check the "Description" field. Ensure that it contains a value and has minimum 10 characters and maximum 50 characters
var descResult = v.Initialize({ name: 'My_Description', errorMessage: 'Description cannot exceed 50 characters!'})
			.exists().isLength({ min: 10, max: 50 })
        		.getResult()

// Combine the results into a single array. Remove all NULL values (Remember that if validation is successful, we return a NULL value. By removing all NULL values, we ensure that only fields with errors have a returned JSON response)
var validationErrors = removeNull([titleResult, ageResult, descResult])]


// Checks if the validationErrors array is empty (Empty means there were no errors) 
if (!emtpyArray(validationErrors)) {
    // Do whatever you need if validation failed (I.e Show the error messages)
} else {
    // Do whatever you need if validation passed
}
```



#### **The validationErrors Object**

Assume that the "my_Title" and "my_Age" fields have errors, then the `validationErrors` array will be as follows:

> [
>
> ​	{result: false, msg: "Title must be min 5 characters long"},
>
> ​	{result: false, msg: "Age cannot be less than 17"}
>
> ]

We can pass this `validationErrors` array to render our .hbs

*Backend (Express)*

```javascript
res.render("form.hbs", {valErrors: validationErrors})
```

*Frontend (HandleBars)*

```html
<ul>
    {{#each valErrors}}
    <li>{{this.msg}}</li>
    {{/each}}
</ul>
```



## Extras

```javascript
// The removeNull Function
removeNull = (arr) => {
    return arr.filter((n) => n)
}


// The emptyArray Function
emptyArray = (arr) => {
    return arr.filter((n) => n).length == 0
}
```





