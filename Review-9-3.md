VisualForce
--------------
What are the controller types?
- Standard (standardController=)
- Custom (controller=)
- Standard Set Controller (standardController=,recordSetVar=)

What is a controller extension?
- Something that extends the functionality of the controllers
- an apex class that extends or overwrites existing controller functionality

What is data binding?
- Modifying data in the controller/server and having those changes be reflected in the visualforce page and vice versa
- Allowing certain data in the controller to have changes made on the visualforce page that are reflected in the controller,
and changes in the controller that are reflected in the visualforce page.

What is expression syntax?
- {!Expression}
- Used to denote where the visualforce ends and apex code is being used, deonotes things like data binding and action binding, as well as referencing variable and methods in the controller

What is included in the view state?
- Elements, components, data, and any values stored in the visualforce page
- All data and elements in the visualforce page and non transient data currently in the controller

What does the transient keyword do?
- Stores data that transfers from one view state to another
- It forces that data to be reset or recalculated upon a view state change. In other words, it makes the variable and instance variable FOR THE VIEW STATE and not the controller.

What is SLDS?
- Salesforce lightning development system, it's similar to bootstrap
- It's a suite of prebuilt CSS classes that you can use to style your page in a standardized way, built to fit how Salesforce typically styles pages.

Write a SOSL query to retrieve Leads and Opportunities that contain the text 'Shipyard' somewhere.
- [FIND '*Shipyard*' IN All RETURNING Leads(id), Opportunities(id)];