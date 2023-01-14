The list of the security requirements descriptions:
1. Only authorized users are allowed to make changes in the application.
2. Users’ passwords shall have the following restrictions: minimal length; minimal number of 
digits and letters in the password.
3. Password save in DB only as a Hash (Password)



# Overview
This page contains the application threat model and detected threats report for JustEatIt project.
The model was created with [Microsoft Threat Modeling Tool](https://aka.ms/threatmodelingtool).
Threat model can be found [here](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/) and HTML version of the report can be found [here](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Report.htm).

## Threat Modeling Report

**Threat Model Name:** Threat Model  
**Owner:**  TeamGroup 
**Description:** App for user to manage his trip. 

### Threat Model Summary

<table>
  <tr> <td>Not Started</td> <td>1</td> </tr>
  <tr> <td>Not Applicable</td> <td>1</td> </tr>
  <tr> <td>Needs Investigation</td> <td>30</td> </tr>
  <tr> <td>Mitigation Implemented</td> <td>0</td> </tr>
  <tr> <td>Total</td> <td>32</td> </tr>
  <tr> <td>Total Migrated</td> <td>0</td> </tr>
</table>

## Diagram: Diagram 1

![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image1.png)

## Interaction: API Request

![API Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image3.png)


**1.  An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges
</td> </tr>
  <tr> <td>Description</td><td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests<td></td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**2. An adversary may gain unauthorized access to REST API due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain unauthorized access to REST API due to weak network configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**3. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**4. An adversary may block access to the application or API hosted on REST API through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on REST API through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

##Interaction: API Response

![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image2.png)

**5. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td> An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**6. An adversary may gain unauthorized access to Web App due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain unauthorized access to Web App due to weak network configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**7. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**8. An adversary may block access to the application or API hosted on Web App through a denial of service attack **

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on Web App through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

##Interaction: DB Request

![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image5.png)

**9. An adversary may abuse weak SQL Database configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may abuse weak  SQL Database configuration.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable SQL Vulnerability Assessment to gain visibility into the security posture of your Azure SQL Database instances. Acting on the assessment results help reduce attack surface and enhance your database security.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**10. An adversary can gain long term, persistent access to an Azure SQL DB instance through the compromise of local user account password(s)**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain long term, persistent access to an Azure SQL DB instance through the compromise of local user account password(s).</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>It is recommended to rotate user account passwords (e.g. those used in connection strings) regularly, in accordance with your organization's policies. Store secrets in a secret storage solution (e.g. Azure Key Vault).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**11. An adversary can deny actions performed on SQL Database due to a lack of auditing**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Repudiation</td> </tr>
  <tr> <td>Description</td> <td>An adversary can deny actions performed on  SQL Database due to a lack of auditing.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable auditing on Azure SQL Database instances to track and log database events. After configuring and customizing the audited events, enable threat detection to receive alerts on anomalous database activities indicating potential security threats.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**12. A compromised identity may permit more privileges than intended to an adversary due to weak permission and role assignments**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>A compromised identity may permit more privileges than intended to an adversary due to weak permission and role assignments</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>It is recommended to review permission and role assignments to ensure the users are granted the least privileges necessary.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**13. An adversary having access to the storage container (e.g. physical access to the storage media) may be able to read sensitive data**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>An adversary having access to the storage container (e.g. physical access to the storage media) may be able to read sensitive data</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable Transparent Data Encryption (TDE) on Azure SQL Database instances to have data encrypted at rest. Use the Always Encrypted feature to allow client applications to encrypt sensitive data before it is sent to the Azure SQL Database.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**14. An adversary can read confidential data due to weak connection string configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can read confidential data due to weak connection string configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Clients connecting to an Azure SQL Database instance using a connection string should ensure encrypt=true and trustservercertificate=false are set. This configuration ensures that connections are encrypted only if there is a verifiable server certificate (otherwise the connection attempt fails). This helps protect against Man-In-The-Middle attacks.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**15. An adversary can gain unauthorized access to Azure SQL DB instances due to weak network security configuration.**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain unauthorized access to Azure SQL DB instances due to weak network security configuration.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure SQL Database instances by configuring server-level and database-level firewall rules to permit connections from selected networks (e.g. a virtual network or a custom set of IP addresses) where possible.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**16. An adversary can gain unauthorized access to Azure SQL database due to weak account policy**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>Due to poorly configured account policies, adversary can launch brute force attacks on  SQL Database</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>When possible use Azure Active Directory Authentication for connecting to SQL Database. Ensure that least-privileged accounts are used to connect to Database server.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

##Interaction: DB Response


![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image6.png)

**17. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td><html>
<body>
<!--StartFragment-->

Ensure that only trusted origins are allowed if CORS is being used.
--


<!--EndFragment-->
</body>
</html></td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**18. An adversary may gain unauthorized access to REST API due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain unauthorized access to REST API due to weak network configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations)</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**19. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**20. An adversary may block access to the application or API hosted on REST API through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on REST API through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

##Interaction: MongoDB Request


![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image4.png)

**21. An adversary may leverage the lack of monitoring systems and trigger anomalous traffic to database**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Tampering</td> </tr>
  <tr> <td>Description</td> <td>An adversary may leverage the lack of intrusion detection and prevention  of anomalous database activities and  trigger anomalous traffic to database</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable Threat detection on Azure SQL database.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**22. An adversary can tamper SSIS packages and cause undesirable consequences**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Tampering</td> </tr>
  <tr> <td>Description</td> <td>The source of a package is the individual or organization that created the package. Running a package from an unknown or untrusted source might be risky.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>SSIS packages should be encrypted and digitally signed </td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**23. An adversary can tamper critical database securables and deny the action**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Tampering</td> </tr>
  <tr> <td>Description</td> <td>An adversary can tamper critical database securables and deny the action</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Add digital signature to critical database securables.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**24.  An adversary can deny actions on database due to lack of auditing**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Repudiation</td> </tr>
  <tr> <td>Description</td> <td>Proper logging of all security events and user actions builds traceability in a system and denies any possible repudiation issues. In the absence of proper auditing and logging controls, it would become impossible to implement any accountability in a system.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that login auditing is enabled on SQL Server.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**25. An adversary can gain access to sensitive data by performing SQL injection**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>SQL injection is an attack in which malicious code is inserted into strings that are later passed to an instance of SQL Server for parsing and execution. The primary form of SQL injection consists of direct insertion of code into user-input variables that are concatenated with SQL commands and executed. A less direct attack injects malicious code into strings that are destined for storage in a table or as metadata. When the stored strings are subsequently concatenated into a dynamic SQL command, the malicious code is executed</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that login auditing is enabled on SQL Server. Ensure that least-privileged accounts are used to connect to Database server. Enable Threat detection on Azure SQL database.Do not use dynamic queries in stored procedures.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**26. An adversary can gain access to sensitive PII or HBI data in database**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>Additional controls like Transparent Data Encryption, Column Level Encryption, EKM etc. provide additional protection mechanism to high value PII or HBI data.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Use strong encryption algorithms to encrypt data in the database.  Ensure that sensitive data in database columns is encrypted. Ensure that database-level encryption (TDE) is enabled. Ensure that database backups are encrypted. Use SQL server EKM to protect encryption keys. Use AlwaysEncrypted feature if encryption keys should not be revealed to Database engine.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**27. An adversary can gain unauthorized access to database due to loose authorization rules**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>Database access should be configured with roles and privilege based on least privilege and need to know principle.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that least-privileged accounts are used to connect to Database server. Implement Row Level Security RLS to prevent tenants from accessing each others data. Sysadmin role should only have valid necessary users .</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**28. An adversary can gain unauthorized access to database due to lack of network access protection**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>If there is no restriction at network or host firewall level, to access the database then anyone can attempt to connect to the database from an unauthorized location</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Configure a Windows Firewall for Database Engine Access.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

##Interaction: MongoDB Response

![Threat Diagram](https://github.com/OleksandrChakalov/TeamGroup/tree/main/Docs/Image7.png)

**29. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**30. An adversary may gain unauthorized access to REST API due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain unauthorized access to REST API due to weak network configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**31. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**32. An adversary may block access to the application or API hosted on REST API through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on REST API through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>
