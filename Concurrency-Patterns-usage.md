### Thread Local Storage pattern
We use this pattern to store the details of who is authenticated.
To indicate a user is authenticated is to set the SecurityContextHolder directly which
uses a ThreadLocal to store these details. In order to get the current username, we
first get a SecurityContext, which is obtained from SecurityHolder. This
SecurityContext keeps the user details in an Authentication object, which is obtained
by calling the getAuth() method.
When request comes to back-end, the authentication filter intercepts a user request,
extracts user details from JWT token and sets it into SecurityContextHolder. This
class is basically a wrapper for thread local storage, so each thread is accosted with a
requests and all child threads have access to currently authenticated users via static
method getAuth(). Also with a help of this pattern, there is no need to pass
user details for all methods because SecurityContextHolder provides a single global
access point to authenticated user.
![image](https://user-images.githubusercontent.com/81757200/212471530-1e816669-0a0e-427c-9778-cda72086b88f.png)

