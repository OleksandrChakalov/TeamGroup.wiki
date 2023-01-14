### Component Interaction Diagram
![image](https://user-images.githubusercontent.com/81757200/212470175-7abbef58-4124-4501-9bc2-160d6ff24cd4.png)

### Resiliency Model 
<html>
<body>
<!--StartFragment-->

ID | Component / Dependency Interaction | Interaction Description
-- | -- | --
1 | User -> Frontend App | All users interact with the website
2 | Frontend App -> API | Make GET/POST/PATCH/PUT request to API
3 | API -> DB | CRUD operations
4 | API -> SQL database | Upload user data

<!--EndFragment-->
</body>
</html>
<html>
<body>

### Resiliency Model (discover)
<!--StartFragment-->

ID | Component / Dependency Interaction | Failure Short Name | Failure Description | Response
-- | -- | -- | -- | --
1 | User -> Frontend App | SSL certificate error | Invalid or expired server certificate | Return error to the client
2 | Frontend App -> API | Non-Existence::DNS | Failure in DNS lookup, either DNS not working or lookup does not return record for the service. ATM is down or broken | Return error to the client
3 | Frontend App -> API | Latency from service | Slow response, server timeout | Return error to the client
4 | Frontend App -> API | Service internal error | API detected internal failure and returned 500 | Return error to the client
5 | Frontend App -> API | Invalid data | Incorrect response from the service, invalid or empty data | Return error to the client
6 | API -> MongoDB | DB connection errors | DB connection error | Return error to the client
7 | API -> SQL database | Bad credentials | Invalid credentials | Return 500 error to the client

<!--EndFragment-->
</body>
</html>


### Resiliency Model (rate)
<html>
<body>
<!--StartFragment-->

№ | Effects | Portion affected | Detection | Resolution | Likelihood | Rate
-- | -- | -- | -- | -- | -- | --
1 | No noticeable effect | Less than 2% | Less than 5 minutes | Between 5 min and 45 min | Less than once a year | 4
2 | Major impairment of core functionality or data loss | More than 50% | Between 5 min and 15 min | Between 5 min and 45 min | More than once a year | 96
3 | Major impairment of core functionality or data loss | More than 50% | Between 5 min and 15 min | Between 5 min and 45 min | More than once a year | 96
4 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a month | 4
5 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a month | 4
6 | Major impairment | More than 50% | Less than 5 minutes | Between 5 min and 45 min | More than once a year | 96
7 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a year | 20

<!--EndFragment-->
</body>
</html>