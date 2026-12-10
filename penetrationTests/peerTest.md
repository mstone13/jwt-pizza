# Joint JWT-Pizza Attack Report

## Self Tests on Megan's Site (12/7/26)
|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A07 - Authentication Failures|
|Severity|0|
|Description| Attempts to reuse old JWT tokens after a user had already logged out where unsuccessful. All attempts resulted in 401 Unauthorized errors, reflected on both the site and Grafana logs.|
|Images|![Authentication Failure Attempt](images/AuthenticationFailureAttack.png)|
|Corrections| No changes are necessary as the attempt did not succeed.|

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A07 - Authorization Failures |
|Severity| 2|
|Description| Attempts to guess a user's password by brute force were successful. The credentials of this site have not been changed from their default. Also, entering no password directly through the backend returned a 200 response, but attempts to recreate this misconfiguration through the front end failed. |
|Images|![Brute Force Attempt](images/BruteForceAttempt.png)|
|Corrections| It is necessary to change all original credentials to be longer and more secure. Also, the backend will be updated in order to check for proper inputs. |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A01 - Broken Access Control |
|Severity| 0|
|Description| Attempts to change and manipulate another user's information through an original user's session were unsuccessful. The attempts resulted in 401 Unauthorized Errors. JWT Pizza Service successfully enforced the access controls. |
|Images|![Broken Access Failure](images/BrokenAccessAttemptFailure.png) ![Broken Access Success](images/BrokenAccessAttemptSuccess.png)|
|Corrections| No changes are necessary as the attempt did not succeed. Authorization checks on the backend for user-specific operations should continue as they currently stand. |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A05 - Injection |
|Severity| 1|
|Description| During security testing, any usernames that contained an apostrophe and submitted through the profile-update endpoint would return an HTTP 500 result from the server. The text result revealed a MySQL syntax error, interval backend file paths, function names, and a stack trace. |
|Images|![Injection Attempt](images/UsernameInjectionAttempt.png)|
|Corrections| The updateUser function in the database file has been updated to use parameterized queries instead of dynamically concatenated SQL. It is also recommended that error handling is centralized and only generic errors are sent to clients (both through the front and backends). |

|Item|Result|
| --- | --- |
|Date|Decenber 7, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A04 - Insecure Design |
|Severity| 3|
|Description| Through the web interface and as a normal customer (no administrative privileges), I was able to change the prices of an order through the web interface. This issue was reflected in a similar manner through BurpSuite. |
|Images|![Price Change Web](images/PriceChangeAttemptWeb.png) ![Price Change BurpSuite](images/PriceChangeAttemptBurpSuite.png)|
|Corrections| The backend should be calculating order prices using database values, not any values provided by the frontend. Also, any changes made to the menu (pizza types, prices, stores) should only be done by authorized users. After careful consideration of the code, it was found that the database trusts prices that are supplied by the customer. The database has been updated to retrieve the menu item's price based on ID and order total using database values. |


## Penetration Tests on Ethan's Site by Megan (12/9/26)

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO7 - Authentication Failure |
|Severity| 2-3 |
|Description| Through BurpSuite, I attempted a brute force password guessing attack on an admin account. All of my guessed passwords failed, but entering an empty string responded with a 200 result. Further testing allowed me to utilize a returned JWT token to enter the admin account dashboard. |
|Images|![BurpSuite Attack](images/PartnerBruteForceSuccess.png) ![Web Brute Force Attack](images/PartnerBruteForceSuccessWeb.png)|
|Corrections| Ensure the backend verifies credentials before returning a JWT token. These checks are already implemented on the front end, but a check for an empty password/email is necessary in JWT-Service. |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO1 - Broken Access Control/Privilege Escalation |
|Severity| 0 |
|Description| Attempts to change a diner's role to that of an admin or franchisee were unsuccessful. The previous role persisted through the attack as well as login/logout. |
|Images|![ Failure](images/PartnerPrivilegeEscalationFailure.png)|
|Corrections| No changes necessary as the attack did not succeed. |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO1 - Broken Access Control/Price Manipulation |
|Severity| 1 |
|Description| A user order was manipulated to cost 0 bitcoin. |
|Images|![Price Change Success](images/PartnerPriceChangeSuccess.png)|
|Corrections| Validation of prices and menu items on the backend is necessary, as well as calculations of those prices. |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO5 - Injection |
|Severity| 0 |
|Description| Various attempts to inject information into the database through SQL injections were unsuccessful. All attempts received a 404 'unknown user' response. |
|Images|![SQL Attack Failure](images/PartnerFailedSQL.png)|
|Corrections| No corrections necessary as the attack did not succeed. It is still advisable to sanitize all user inputs before calling the database. |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO7 - Authentication Failure |
|Severity| 0 |
|Description| Attempts to utilize a JWT token that belongs to another user, admin, or franchisee were unsuccessful. All responses returned a 401 "Unauthorized" response. |
|Images|![JWT Authorization Failure](images/PartnerIncorrectJWTFailure.png)|
|Corrections| No corrections necessary as the attack did not succeed. |


## Self Tests on Ethan's Site by Ethan (12/7/26)

_Methodology note: I was unable to get the Burp Suite proxy browser to connect (it returned ERR_CONNECTION_RESET even with Intercept off and the listener confirmed active on 127.0.0.1:8080). Evidence was therefore captured via direct HTTP requests from the command line and, where an attack was reproducible in a normal browser, via web-UI screenshots._

|Item|Result|
| --- | --- |
|Date|December 7, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| A07 - Authentication Failures |
|Severity| 3 |
|Description| The seeded admin account a@jwt.com still used the default password "admin", which returned a valid admin JWT and full administrator access to the dashboard. |
|Images|![Login with the default admin password shown](images/EthanSelfDefaultAdminLogin.png) ![Admin dashboard reached with the default credentials](images/EthanSelfAdminDashboard.png)|
|Corrections| Changed the admin password (and the other seeded accounts) away from the known default. |

|Item|Result|
| --- | --- |
|Date|December 7, 2026|
|Target|https://pizza-service.trobarg329.click/|
|Classification| A05 - Security Misconfiguration |
|Severity| 1 |
|Description| Error responses included stack traces that revealed server file paths and code structure. |
|Images|![Login attempt with a non-existent account](images/EthanSelfBadLogin.png) ![Response body exposing the stack trace and server file paths](images/EthanSelfStackTrace.png)|
|Corrections| The error handler now returns only the message to the client and keeps the stack in the server logs. |

|Item|Result|
| --- | --- |
|Date|December 7, 2026|
|Target|https://pizza-service.trobarg329.click/|
|Classification| A04 - Insecure Design |
|Severity| 2 |
|Description| The order price was taken from the client's request, so an order could be placed for $0 instead of the real menu price. |
|Images|![Command-line result that a price-0 order was accepted](images/EthanSelfPricingResult.png)|
|Corrections| The service now looks up each item's price from the menu by id and ignores the client-supplied price. |

|Item|Result|
| --- | --- |
|Date|December 7, 2026|
|Target|https://pizza-service.trobarg329.click/|
|Classification| A05 - Security Misconfiguration |
|Severity| 1 |
|Description| The public /api/docs endpoint revealed the database host name to unauthenticated callers. |
|Images|![Command-line result of the /api/docs database host leak](images/EthanSelfDocsLeakResult.png)|
|Corrections| Removed the database host from the docs response. |

|Item|Result|
| --- | --- |
|Date|December 7, 2026|
|Target|https://pizza-service.trobarg329.click/|
|Classification| A07 - Authentication Failures |
|Severity| 1 |
|Description| Login had no rate limit, so repeated password guesses were never slowed or blocked. |
|Images|![Command-line result of repeated logins with no lockout](images/EthanSelfRateLimitResult.png)|
|Corrections| Added rate limiting to the login endpoint. |


## Penetration Tests on Megan's Site by Ethan (12/8/26)

_Methodology note: I was unable to get the Burp Suite proxy browser to connect (it returned ERR_CONNECTION_RESET even with Intercept off and the listener confirmed active on 127.0.0.1:8080). Evidence was therefore captured via direct HTTP requests from the command line and, where an attack was reproducible in a normal browser, via web-UI screenshots._

|Item|Result|
| --- | --- |
|Date|December 8, 2026|
|Target|https://pizza.cs329pizza.click/|
|Classification| A07 - Authentication Failures |
|Severity| 3 |
|Description| The default admin account a@jwt.com seemed to still use the password "admin", returning a valid admin JWT (user id 1, role admin). The admin dashboard shows Megan's pizzaPocket franchise and SLC store, though interestingly, all the users were already gone. |
|Images|![Login with default credentials a@jwt.com / admin](images/EthanPeerDefaultAdminLogin.png) ![Megan's admin dashboard reached with the default credentials](images/EthanPeerAdminDashboard.png)|
|Corrections| Recommended to Megan: change the default admin password and reseed without a known default. |

|Item|Result|
| --- | --- |
|Date|December 8, 2026|
|Target|https://pizza-service.cs329pizza.click/|
|Classification| A05 - Security Misconfiguration |
|Severity| 2 |
|Description| CORS reflected any requesting origin and set access-control-allow-credentials: true, so any third-party site should theoretically be able to make credentialed cross-origin requests to the API. |
|Images|![Origin http://evil.example.com reflected with credentials allowed](images/EthanPeerCors.png)|
|Corrections| Recommended to Megan: reflect only an allowlist of known front-end origins instead of echoing any origin. |

|Item|Result|
| --- | --- |
|Date|December 8, 2026|
|Target|https://pizza-service.cs329pizza.click/|
|Classification| A05 - Security Misconfiguration |
|Severity| 1 |
|Description| Error responses included stack traces exposing server file paths and code structure (such as body-parser internals and the source file database.js at line 207). |
|Images|![Malformed request returning a stack trace with /usr/src/app paths](images/EthanPeerStackTrace.png)|
|Corrections| Recommended to Megan: return only the error message to clients and keep the stack in server logs. |

|Item|Result|
| --- | --- |
|Date|December 8, 2026|
|Target|https://pizza-service.cs329pizza.click/|
|Classification| A05 - Security Misconfiguration |
|Severity| 1 |
|Description| The public /api/docs endpoint disclosed the RDS database cluster host to unauthenticated callers. |
|Images|![Unauthenticated /api/docs exposing the RDS cluster host](images/EthanPeerDocsLeak.png)|
|Corrections| Recommended to Megan: remove the database host from the docs response. |

|Item|Result|
| --- | --- |
|Date|December 8, 2026|
|Target|https://pizza-service.cs329pizza.click/|
|Classification| A07 - Authentication Failures |
|Severity| 1 |
|Description| Login appeared to have no rate limit; 100 rapid failed guesses were all processed with no 429 and no lockout, potentially allowing unthrottled password brute force. |
|Images|![100 rapid failed logins all returning 404 with no 429 or lockout](images/EthanPeerRateLimit.png)|
|Corrections| Recommended to Megan: add rate limiting to the login endpoint. |

Additional note: When testing various attacks on Megan's site, orders I placed declaring price 0 were recorded at the true menu price, so the "$0 order" bypass didn't work.


## Combined summary of Learnings

### Ethan

The main thing I learned was from the major vulnerability that my own self-testing completely missed. Megan showed that logging in as a@jwt.com with an empty password (or with no password field at all) returned HTTP 200 and a valid admin token. The cause was a logic bug in getUser: the credential check was written so that when the password was empty or missing, the bcrypt comparison was skipped entirely and any existing user was treated as authenticated. The lesson I take from this is that authentication has to fail closed and inputs should be validated at the boundary. I fixed it by rejecting empty or missing credentials at the login route, always running the bcrypt comparison in getUser, and giving the internal lookup its own path, plus regression tests so it cannot come back.

Another thing I learned had to do with the difference between what the frontend displays and what the backend actually records. Megan pointed out that she could manipulate an order's price down to 0 on the frontend. When I reproduced it against the backend, though, the order was still recorded at the true menu price, because the service recalculates each item's price from the menu and ignores whatever the client sends. That left me with a design question I'm still not sure about though: should the frontend correct the displayed price to match the backend, or deliberately leave the tampered price on screen? Leaving it might actually be the safer choice, since correcting it would tell an attacker their tampering was caught, while letting the fake price stand gives away nothing about what the server really did.

## Megan

It was amazing to be able to work with another classmate to help find all of the vulnerabilities that existed on both of our systems. Ethan was able to identify a lot of bugs that existed in my backend code that I did not know about ahead of time. Even simple things like what information I am publicly displaying through my site result in an attack surface that leaves my system available for an entire shutdown or DoS attack. Luckily the vulnerabilities that Ethan pointed out (changing the default passwords as well as what information is being displayed to all users) are simple changes and I could put those into my system relatively quickly. I find the security aspect of building a site to be especially interesting, as a dedicated and skilled attacker will use any means necessary to enter a system. It can be extremely difficult to keep the balance between maintaining a user-friendly interface, allow shortcuts for developers/admins, and preventing any and all attacks from persisting. 
