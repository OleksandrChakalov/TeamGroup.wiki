**This project is a single-page application with 3-tier architecture:**
### Presentation tier 
* This tier occupies the top level of the application. It is built with React.js, sends content to browsers, and displays information in the form of a graphical user interface (GUI), which allows users to can access it directly. It communicates with other layers by putting out the results to the browser and other tiers through API calls. 
### Application Tier
* This tier processes the business logic for the application, it builds a bridge between the presentation layer and the data layer to make communication faster between the presentation and data layer. The application tier is developed in the C# programming language, which is object-oriented. That's why we follow the SOLID principles. Also, we used the .NET 5, ASP.Net Core Framework
### Data Tier
* This tier consists of such databases as SQL database for user management and NoSQL for user trips, and a program for managing read and write access to a database.  

![image](https://github.com/OleksandrChakalov/TeamGroup/blob/main/Docs/architecture.png)

