# Components of an Advertisement



This feature of the website allows a user to post an advertisement for a product or services that he wishes to sell. By posting the ad, any clients who are interested can view the post. 

To post an ad, once the button on the top right hand corner of the Home WebPage labelled “Post Ad” is clicked. A new page will be opened with a template of questions to be answered by the user. The basic properties that this new page will hold is:

### Set of Questions:

**Title:**
* name of the product/service that he/she wishes to sell

**Price:**
*  the amount of money that he/she hopes to get in return for the good.

**Location:**
* the particular place where the product/service is situated.
* Format: Street Address, City, Province, Postal Code

**Description:** 
* Detailed information about the product (ex: conditions). 
* Contact Information (ex: name, telephone number, email etc.)
                      
### Submit Button:
When the button is clicked this finalizes the ad being created and sends the address of the form to a location within the website where the public can view it.

editing...



# Categories and SubCategories

The list of categories and subcategories is defined in a json file name "category.response.json" located at the src folder.

The json file contains a list of category objects, with the category object containing following attributes:
* key - as an identifier
* name - as a label displayed on the page
* subcategories - a list of category objects as child elements.
The file is loaded synchronously through the "require" api and cached in the application. Any changes in the file, the node js application has to be restarted or the signin user has to reconnect, to reload the json file.

The methods filterSubCategories and getCategories in the action layer are used to manipulate the JSON object into a list suitable for the presentation in the component vue.






