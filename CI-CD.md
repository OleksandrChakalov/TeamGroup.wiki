# CI/CD

### Build and test pipeline 
Build and test pipeline executes automatically upon the creation of a new pull request to the main branch and triggers again upon any subsequent push to the main branch.

![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/7edd510f-4bc7-445b-9ffd-a5058d3ecd32)
![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/04876285-44d8-4475-951f-4a3743f9469c)

In pipeline, we have jobs for building backend and frontend, running tests, Lintner, and generating reports. 
If any of this job's fails, the build will be failed

![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/288a4737-62c5-429d-9bd3-6105ce4e8195)

Also if test coverage target is not reached pipeline should fails
![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/02fb7916-8295-41f7-a843-8faa1127e9a8)


### Test reports 
Test reports is available on codecov by link https://app.codecov.io/github/OleksandrChakalov/TeamGroup

![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/58aca0a5-9a52-4649-9a97-5768c91f8912)

Also, bot adds a report to each MR

![image](https://github.com/OleksandrChakalov/TeamGroup/assets/81757200/fe6ddfae-ba65-458e-9d5e-0611c701de44)

