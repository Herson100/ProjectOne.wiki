VisualForce
--------------
What are the controller types?
- Standard
- Custom
- Standard Set Controller

What is a controller extension?
- Something that extends the functionality of the controllers

What is data binding?
- Modifying data in the controller/server and having those changes be reflected in the visualforce page and vice versa

What is expression syntax?
- {!Expression}

What is included in the view state?
- Elements, components, data, and any values stored in the visualforce page

What does the transient keyword do?
- Stores data that transfers from one view state to another

What is SLDS?
- Salesforce lightning development system, it's similar to bootstrap

Write a SOSL query to retrieve Leads and Opportunities that contain the text 'Shipyard' somewhere.
- [FIND '*Shipyard*' IN All RETURNING Leads(id), Opportunities(id)];