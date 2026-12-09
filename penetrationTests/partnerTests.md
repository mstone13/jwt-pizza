## Penetration Tests on Partner's Site (12/9/26)
Partner: Ethan Collier

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO7 - Authentication Failure |
|Severity| 2-3 |
|Description| Through BurpSuite, I attempted a brute force password guessing attack on an admin account. All of my guessed passwords failed, but entering an empty string responded with a 200 result. Further testing allowed me to utilize a returned JWT token to enter the admin account dashboard. |
|Images|![BurpSuite Attack](PartnerBruteForceSuccess.png) ![Web Brute Force Attack](PartnerBruteForceSuccessWeb.png)|
|Corrections| X |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO1 - Broken Access Control/Privilege Escalation |
|Severity| 0 |
|Description| Attempts to change a diner's role to that of an admin or franchisee were unsuccessful. The previous role persisted through the attack as well as login/logout. |
|Images|![ Failure](PartnerPrivilegeEscalationFailure.png)|
|Corrections| No changes necessary as the attack did not succeed. |

|Item|Result|
| --- | --- |
|Date|Decenber 9, 2026|
|Target|https://pizza.trobarg329.click/|
|Classification| AO5 - Injection |
|Severity| 0 |
|Description| Various attempts to inject information into the database through SQL injections were unsuccessful. All attempts received a 404 'unknown user' response. |
|Images|![SQL Attack Failure](PartnerFailedSQL.png)|
|Corrections| No corrections necessary as the attack did not succeed. It is still advisable to sanitize all user inputs before calling the database. |
