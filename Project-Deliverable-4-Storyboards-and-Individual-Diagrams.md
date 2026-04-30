# Overall Deliverable 4 Storyboard:
<img width="1000" height="700" alt="3d9adaaa-a57a-448d-9df7-6447cab47da2" src="https://github.com/user-attachments/assets/01f6ce67-dd55-4149-abf4-c081d86c4d62" />




# **Will Seibert's Diagrams**

-Will Seibert was assigned to code the set price feature

1.Class Diagram

<img width="997" height="512" alt="productClassDiagramImage" src="https://github.com/user-attachments/assets/e8d54e24-4bd7-4ad7-a117-22ccea4919c9" />


2. Storyboarding for editing price feature


<img width="1407" height="1074" alt="largeprice" src="https://github.com/user-attachments/assets/8e50c62f-a045-42f4-ac7c-8166edd2b4ab" />


3.

<img width="463" height="360" alt="addpart1" src="https://github.com/user-attachments/assets/97b18283-2849-4f52-ae5c-28677699690f" />


<img width="433" height="363" alt="addpart2" src="https://github.com/user-attachments/assets/22169a72-75ed-4ad1-b7ef-10dba91f3833" />

4.Use Case diagram


<img width="480" height="443" alt="IMG_3532" src="https://github.com/user-attachments/assets/ace76cef-1eeb-465e-945f-6cb82ec44db4" />

explanation:
in order to interact with the inventory functions you need to click on the app and then the inventory button.
The database provides the inventory for the app.
When you add something to the app, that modifies the database.
To do any of the functions for editing the item, you need to go the edit item page. Editing the item requires changes to the database.

# Phil's Diagrams
1.
<img width="1073" height="689" alt="ab26c6e6-c9e9-4663-84b6-cb5f17eda7f8" src="https://github.com/user-attachments/assets/f3f57401-13e9-4087-a442-23e23fb11360" />

2.
<img width="733" height="1177" alt="040603c0-ee76-445a-bbda-71ef35a43faf" src="https://github.com/user-attachments/assets/ae382141-e5f9-40eb-93b4-b039ae17c61a" />

3.
<img width="1025" height="669" alt="11a56883-54a1-439d-92a7-98663afb8d70" src="https://github.com/user-attachments/assets/71f0d31a-cee1-4a17-9264-515bb1885dcc" />

4.
<img width="709" height="1224" alt="1c180354-e5a3-4797-b0f3-fc4e25402fa8" src="https://github.com/user-attachments/assets/ffe32f12-7388-490f-801f-9fe7aa35cfad" />




# Iqra's Diagrams
1.
<img width="1536" height="1024" alt="layered architecture diagram" src="https://github.com/user-attachments/assets/24d95be8-9198-4fcf-8b3c-eb8a96d3d1e2" />
This diagram illustrates the three tier architecture of the Store Management App. The UI layer (which is the React and MaterialUI) interacsts with the business logic layer (which is Next.jsAPI Routes and Node.js) which in turn communicates with the persistance layer (which is PostgreSQL). It also shows how user actions flow downward through the system and data responses flow upward, maintaining clear separation of concerns.
2.
<img width="1536" height="1024" alt="conceptual class diagram" src="https://github.com/user-attachments/assets/48df453d-1a33-45b4-a501-f234ec25c456" />
This diagram models the problem domain of the inventory management app and it identifies the 6 core entities (User, Inventory, Product, Alert, Logistics, and SupplierSystem) and their relationships. It captures how users interact with inventory, how alerts monitor product quantities, and how logistics and suppliers support restocking operations.
3.
<img width="1536" height="1024" alt="detailed class diagram" src="https://github.com/user-attachments/assets/4eaa5b80-4205-4aee-97e6-9b67943ffce3" />
This diagram represents the implementation level structure of the app. It also includes the UI components (Homepage, InventoryPage, AlertsPage, LogisticsPage), business logic classes (ProductService, AlertService, SupplierSystem), and the persistence layer (Database). It also demonstrates how each class's attributes and methods align with the layered architecture and maintain modular design.
4.
<img width="1536" height="1024" alt="sequence diagram" src="https://github.com/user-attachments/assets/9f433dd8-a1f0-4cd4-85bc-ce2333c656d2" />
This sequence diagram visualizes the runtime flow for the "View Inventory" use case. It also traces interactions between the User, HomePage, InventoryPage, ProductService, and Database. The diagram shows how the system retrieves and displays inventory data, and optionally updates quantities when the user clicks the pen icon.

# Keshav's Diagrams
1.
<img width="653" height="218" alt="Screenshot 2026-04-30 130833" src="https://github.com/user-attachments/assets/f8f372d6-f176-4062-ad66-091bbc6be79f" />
2.
<img width="705" height="271" alt="Screenshot 2026-04-30 131028" src="https://github.com/user-attachments/assets/3a237aa1-3b5b-41ff-ba13-8a76ac178adf" />
3.
<img width="1237" height="422" alt="Screenshot 2026-04-30 131118" src="https://github.com/user-attachments/assets/1c6ede85-f399-4888-bc43-b8869c694121" />
4.
<img width="1233" height="450" alt="Screenshot 2026-04-30 131245" src="https://github.com/user-attachments/assets/19877e26-71be-4bf6-9fc8-ccb3489bbdd7" />


# Kenzie's Diagrams
1.
<img width="863" height="379" alt="image" src="https://github.com/user-attachments/assets/8f36d912-56a3-4c84-8fbf-38b266651809" />

2.
<img width="692" height="365" alt="image" src="https://github.com/user-attachments/assets/e74d84da-60a8-4085-9a9e-cc67b6ded7d5" />

3.
<img width="707" height="323" alt="image" src="https://github.com/user-attachments/assets/93061b14-4bfe-4c0f-aa5e-7865a689f8fd" />

4.
<img width="618" height="421" alt="image" src="https://github.com/user-attachments/assets/138dd27b-b493-41fa-84b8-a98ab9b850a6" />



**Issues with this project**

Difficulty getting everyone to connect to the database-eventually we revealed that we needed to do a mongo directuri line in the local env folder
Difficulties finding out how to convert a text field into numerical input was an issue, solved by figuring out that parseFloat was used by java script
Additionally difficulty with modifying price, until it was realized that the code for setting the price actually effected the description
