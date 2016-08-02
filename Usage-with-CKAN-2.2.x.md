Usage
-------
*Using this module assumes that CKAN server can access the database which is being proxied via resource.*

Create a dataset and navigate to resource adding form:
![create-resource](http://i.imgur.com/B7jAl7T.png)

Upon clicking on the DataProxy button, following fields appear:
![dataproxy-fields](http://i.imgur.com/iQexXDM.png)

 - The interface assists by providing default ports for various database types
 - Connection string (URL field) is automatically generated based on entered values
 - Connection string can be modified to pass additional parameters if necessary
 - Password will be encrypted with AES256 block cipher and replaced with \_password\_ placeholder

Upon navigating to the resource, recline will automatically render preview:
![recline-preview](http://i.imgur.com/OCA4tMf.png)
The resource is also accessible at api/3/action/datastore_search regardless if datastore extension itself is set up or not. The API response format is compatible with datastore resources*