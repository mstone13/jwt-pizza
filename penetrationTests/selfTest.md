## Penetration Tests on Personal Site (12/7/26)
|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A07 - Authentication Failures|
|Severity|0|
|Description| Attempts to reuse old JWT tokens after a user had already logged out where unsuccessful. All attempts resulted in 401 Unauthorized errors, reflected on both the site and Grafana logs.|
|Images|![Authentication Failure Attempt](AuthenticationFailureAttack.png)|
|Corrections| No changes are necessary as the attempt did not succeed.|

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A07 - Authorization Failures |
|Severity| 2|
|Description| Attempts to guess a user's password by brute force were successful. The credentials of this site have not been changed from their default. Also, entering no password directly through the backend returned a 200 response, but attempts to recreate this misconfiguration through the front end failed. |
|Images|![Brute Force Attempt](BruteForceAttempt.png)|
|Corrections| It is necessary to change all original credentials to be longer and more secure. Also, the backend will be updated in order to check for proper inputs. |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A01 - Broken Access Control |
|Severity| 0|
|Description| Attempts to change and manipulate another user's information through an original user's session were unsuccessful. The attempts resulted in 401 Unauthorized Errors. JWT Pizza Service successfully enforced the access controls. |
|Images|![Broken Access Failure](BrokenAccessAttemptFailure.png) ![Broken Access Success](BrokenAccessAttemptSuccess.png)|
|Corrections| No changes are necessary as the attempt did not succeed. Authorization checks on the backend for user-specific operations should continue as they currently stand. |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A05 - Injection |
|Severity| 1|
|Description| During security testing, any usernames that contained an apostrophe and submitted through the profile-update endpoint would return an HTTP 500 result from the server. The text result revealed a MySQL syntax error, interval backend file paths, function names, and a stack trace. |
|Images|![Injection Attempt](UsernameInjectionAttempt.png)|
|Corrections| The updateUser function in the database file has been updated to use parameterized queries instead of dynamically concatenated SQL. It is also recommended that error handling is centralized and only generic errors are sent to clients (both through the front and backends). |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A04 - Insecure Design |
|Severity| 3|
|Description| Through the web interface and as a normal customer (no administrative privileges), I was able to change the prices of an order through the web interface. This issue was reflected in a similar manner through BurpSuite. |
|Images|![Price Change Web](PriceChangeAttemptWeb.png) ![Price Change BurpSuite](PriceChangeAttemptBurpSuite.png)|
|Corrections| The backend should be calculating order prices using database values, not any values provided by the frontend. Also, any changes made to the menu (pizza types, prices, stores) should only be done by authorized users. After careful consideration of the code, it was found that the database trusts prices that are supplied by the customer. The database has been updated to retrieve the menu item's price based on ID and order total using database values. |
