JQuery is included in Confluence by default. Its methods can be accessed through AJS.$, which searches through the DOM
As an example, to search for ```<p id="demo"> (i.e. a <p> tag with id demo)```, the following code can be used:

`AJS.$("#demo");`

**NOTE** : use the toInit method every time AJS is called. This will ensure that the JQuery codes are called only after AJS has been successfully initialized. In order to use the toInit method, include the following:

`AJS.toInit(function(){
	<!-- INSERT THE JS CODES HERE -->
});`

Below is sample code using JQuery to display current login user and current page detail

# Step -1
   ![](https://github.com/SinghPuneet/js-confluence/blob/main/resources/JQuery-1.JPG) 
# Step -2
  ![](https://github.com/SinghPuneet/js-confluence/blob/main/resources/JQuery-2.JPG)
# Step -3
  ![](https://github.com/SinghPuneet/js-confluence/blob/main/resources/JQuery-3.JPG)


