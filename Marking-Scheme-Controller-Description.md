### Marking-schemes Controller:
This controller manages the flow of control between its different views like add, update and delete and the database.The corresponding actions are:
* **index:**
This function collects all the data and simply displays it within the ev_admin layout.
* **add_marks:**
This function is created to add a new marking scheme.Once the user enters the new marking scheme,the data is  then saved in field named display_name in the database. For a successful scenario, the page will be redirect to index view page or else again to the add_marks view page.
* **update_marks:**
The functionality of this action is to provide an option to update any previously added marking scheme.For this,it takes an id as a parameter.This id corresponds to the id of the scheme that user wants to update.For a given id,it will find the data and pre-set it in the tabs provided.All what the user needs to do is to make necessary changes and save it.
* **delete-marks:** 
If at any time the user wants to delete the marking scheme, then this action allows th user to do so.