## This project is a single-page application with 3-tier architecture:
### Presentation tier 
* This tier occupies the top level of the application. It is built with React.js, sends content to browsers in the web development frameworks, and displays information in the form of a graphical user interface (GUI), which allows users to can access it directly. It communicates with other layers by putting out the results to the browser and other tiers through API calls. 
### Application Tier
* This tier processes the business logic for the application, it builds a bridge between the presentation layer and the data layer to make communication faster between the presentation and data layer. The application tier is coded in .NET
### Data Tier
* This data tier consists of databases (MongoDB, SQL Server on EC2) and a program for managing read and write access to a database.  

![image](https://user-images.githubusercontent.com/81757200/212465676-0e3115c9-ed27-4729-8caf-21a44a0a922d.png)

