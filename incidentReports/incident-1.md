## Incident #1: 2026-12-05 11-47-00

### Summary
Between the hour of 11:47 AM and 12:33 PM, the JWT pizza factory began
to reject all order requests from my JWT pizza service. These orders were met with the 
message "Failed to fulfill order at factory" until I utilized the fix-it link provided in 
the error response. As far as could be seen from the Grafana metrics, the login, logout,
and menu retrieval functionalities were unaffected during the shutdown period. Overall,
the incident lasted for about 46 minutes before being resolved. The severity of this incident 
was high, as the main purpose of the system was completely shut down. 

### Detection
The incident was detected by multiple Grafana alerts that had been set up across the 
majority of my dashboard panels. Because not all system functionality had been shut 
down, only some alerts went off, but it was enough to be able to understand and 
resolve the issue. When the alerts were triggered, Megan Stone (JWT Pizza Developer) was notified through email.
The alarms that were received at the time of the incident include:
* **Pizza Purchase Error Total**: Raised above the threshold of 0.02/s, up from a baseline of near 0
* **Purchase/Pizza Creation Latency**: Dropped from a norm of ~130 to under 10
* **HTTP Error Total**: Raised above the threshold of 0.02/s, up from a baseline of 0.0003/s 

### Impact
All pizza orders failed from around 11:47 AM to 12:33 PM, which is about 46 minutes. This incident affected 100% of users,
as absolutely no pizza requests were succeeding on the JWT Factory end. These users experienced an error response instead
of the regular check-out and verification functionalities.

The menu retrieval, login, and logout functionalities were not impacted during this time, and
they continued at a normal rate during the period. 

### Timeline

- _11:47 AM_ - Grafana Alerts sent to the JWT Pizza Developer email.
- _~12:15 PM_ - As the JWT Pizza Developer Megan Stone had been away from the system at the time of the alerts, the debugging
process did not begin until later.
- _12:15 PM_ - 12:30 PM - Debugging process, time spent understanding the changes in the Grafana panels.
- _~12:32 PM_ - After a few attempts to reproduce the error along with my simulated traffic, the response body
returns a link to end the chaos.
- _12:35 PM_ - The **HTTP Error Total** alert reports as _resolved_.
- _12:37 PM_ - The **Pizza Purchase Error Total** alert reports as _resolved_.
- _12:38 PM_ - The **Purchase/Pizza Creation Latency** alert reports as _resolved_.
- _12:40 PM_ - All metrics confirm recovery, only the simulated traffic is reported across the panels.

### Response
After receiving an email at 11:47 AM, Megan Stone came online around 12:15 PM in the JWT Pizza Service and Grafana JWT Pizza
Dashboard. While studying the dashboard panels in order to understand the issue, the developer worked towards reproducing the
issue.

### Root Cause Analysis
The cause of the incident was found to be coming from the JWT Pizza Factory rather than the JWT Pizza Service backend
or JWT Pizza frontend. As part of the chaos testing, the pizza order requests were deliberately failing. This became
clear from the failure response that read "failure to fulfill order at factory." It was also clear that all other HTTP
requests (logins, menu traffic, account authentications) stayed at normal rates for the simulated traffic, which demonstrates
that the server and authentication functionalities were working. Interestingly, my backend did not log the factory's response
properly, so I had to reproduce the failure on my own to find the message. 

### Resolution
As stated above, the failure was reproduced through Bash with a curl command similar to those of my simulated traffic.
After attempting to login and order a pizza through said curl command, the error response was printed, as well as the 
URL to end the chaos. No JWT Pizza Service code changes were necessary, as the order failures were clearly coming from
the JWT Pizza Factory. 

### Prevention
As this failure was a result of the JWT Pizza Factory and none of the JWT Pizza Service code, nothing could have been
prevented on the service side. However, there are ways in which detection time can be improved as a way to resolve similar
issues in the future more quickly. Similar issues have been seen on the Grafana metrics when there are issues with pushing
metrics from the service (i.e. the panels demonstrate low latency when in reality the metrics are simply not pushed), so 
more robust testing on current metrics, logs, and panels is necessary. 

### Action items
1. Log the factory's response body properly so the cause appears in the Grafana log panel
2. Add a more descriptive and specific server error alert ('pizza_http_response_server_error_total')
3. Further testing on Grafana alerts
4. Notify the JWT Factory development team to resolve any issues on their end
