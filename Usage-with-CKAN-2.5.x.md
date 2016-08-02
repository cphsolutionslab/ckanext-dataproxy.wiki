*Using this module assumes that CKAN server can access the database which is being proxied via resource.*

Create a dataset and navigate to resource adding form:
![create-resource](http://i.imgur.com/B7jAl7T.png)

Upon clicking on the DataProxy button, following fields appear:
![dataproxy-fields](http://imgur.com/xlfYRho.png)

 - The interface assists by providing default ports for various database types
 - Connection string (URL field) is automatically generated based on entered values
 - Connection string can be modified to pass additional parameters if necessary
 - Password will be encrypted with AES256 block cipher and replaced with \_password\_ placeholder


If you navigate to the resource right now, you will find that it has no views:
![no-views](http://imgur.com/97KFzvz.png)

In order to preview the resource, you must create a dataproxy explorer view for it:
![create-view-1](http://imgur.com/DEWP8oP.png)
![create-view-2](http://imgur.com/W2UcJ7L.png)

Now, if you navigate to the resource, you will be able to preview it:
![recline-preview](http://imgur.com/nvbzAuI.png)

The resource is also accessible at api/3/action/datastore_search regardless if datastore extension itself is set up or not. The API response format is compatible with datastore resources*