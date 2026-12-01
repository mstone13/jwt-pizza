# Curiosity Report: Open Telemetry (OTel)

While completing the readings for Grafana and the Metrics deliverable, I read a bit about Open Telemetry and took note of it for a potential curiosity report. The Metrics deliverable made the most sense to me out of all
of the deliverables so far--it allowed me
to better understand what I should be expecting from my system, spot errors quickly, and the different types of metrics, logs, and annotations I could include. Using the Open Telemetry standards in the deliverable was
extremely helpful, and I found myself wanting to learn more about it with the hope of improving my own metrics and finding out what more can be done with the service.

Overall, the concept of observability that we discussed at length in class spoke to me. It's so simple, yet it is a concept that can be easily forgotten or put off until something goes absolutely wrong with a system.
Understanding the need traces, metrics, and logs should be cemented in the mind of any aspiring developer. The readings from class also describe four 'Golden Signals' that describe the top four most important
observations that a system needs: latency, traffic, errors, and saturation. I wonder what other observations can be included, how these golden signals can be expanded upon, and what metrics are often overlooked.

## What is Open Telemetry?
In general, Open Telemetry is an observability framework designed to facilitate the generation, exportation, and collection of 'telemetry data', which includes traces, metrics, and logs. OTel includes a collection of standards, APIs, SDKs, and the necessary tools for utilizing telemetry data properly. While Open Telemetry itself is
not an observability backend, it can be used with a variety of observability backends, including open source tools. Open Telemetry provides the specifications, standards, and core components of metrics, but allows users
to implement those standards to fit their specific needs. While Grafana is used as a method of visualizing and understanding telemetry data from a system, Open Telemetry is used as a way to instrument and collect said data.
These services can be used together or independently.

### Main Benefits of Open Telemetry:
* **Standard Protocol:** standardization across different technologies provides easier management of monitoring across complex systems.
* **Vendor Independence:** without standard instrumentation, switching from one monitoring platform to another would require refactoring/rewriting significant portions of a system.
* **Proactive Monitoring/Alerting:** problems can be caught and fixed before users even notice a problem.

### Challenges
* **Configuration Complexity:** depending on how complex a system is, a lot of implementation, configuration, and maintenance can be put into the observability features than what is worth it.
* **Performance Overhead:** similar to many tools that we use in CS 329, using Open Telemetry to collect telemetry data can have potentially high costs and lead to poor system performance if not implemented properly.
* **Information Overload:** it is the responsibility of the user to determine what data is necessary for monitoring, else the monitoring infrastructure becomes overwhelmed.

*Like with other observability tools, careful implementation and usage becomes the responsibility of the user. Tools like Open Telemetry have the potential for high costs and poor performance, but only if it is
not implemented and utilized correctly.*

## Research

### What's so great about it?
As it is clear that there is a lot of overlap between Open Telemetry and all that we have learned in class about observability, metrics, and logs,
I wanted to expand upon those topics and find out what other
information could be gleaned from my existing metrics and what functionalities OTel could add to them. Some of the more interesting aspects of OTel and observability in general include _metric summaries_ and _exemplars_. These functionalities expand upon basic metrics/logs and allow developers to understand the distribution of measurements over time or to connect certain measurements to a specific event/trace.

| Function | Purpose | Difference from Normal Metrics |
| --- | --- | --- |
| Summary | Demonstrates distribution statistics | Includes a timestamp when the value was sampled, a sum of the values, an independent set of Attribute name-value pairs, and a set of quantile values (see experiment). |
| Exemplars | Connects a metric to an individual trace | Includes a clear connection to the associated trace (usually by Trace ID), allows for quick identification of reasoning behind the specific metric. Not all metrics have to include exemplars, just the extremes. |

## Current State of Art / Connections to the Course / Security Considerationss

## Experiment
As observability and metrics have constituted a large part of the JWT project recently, I wanted to add upon my existing metrics to improve what exactly I can learn about my system while it is running. As my metrics stand now, I am able to see numbers over time and I am alerted when one of the metrics reaches or exceeds a set limit. For my experiment, I will create a plan for Open Telemetry standards that would be especially beneficial to my JWT Pizza System. I will also compare my current metrics implementation against the OTel standardizations and find potential improvements in my own system. Especially moving forward with Chaos and Penetration testing, these improved metrics could prove extremely beneficial to the head of the JWT Pizza Factory. 

As I researched the specifics of the OTel metrics standardizations, I compared what is expected by OTel to what I currently have implemented in my own system. Besides some slight naming differences, one of the biggest differences caught my attention--total vs. distribution. For example, the HTTP request latency metrics in my current project are demonstrated as a total over time. I am able to see exactly how many requests were made at a certain time. While this can be useful for smaller systems (as mine is), more complicated systems require more information from their metrics. One OTel functionality that is especially useful is a Histogram, which would record the duration of individual requests and group the observations into buckets. As it is now, the accumulated latency does not demonstrate the individualistic information of the requests and how the latency is distributed across requests. 

To experiment with these new metrics so that my metrics could come closer to the OTel standards, I added time-based request duration buckets and a histogram to record individual HTTP request durations across said buckets. Then, I added two new buckets to my Pizza Grafana Dashboard. The first displays the 95th percentile of HTTP request duration over time. This makes it much easier to see the response time below which approx. 95% of requests are being completed. If a certain request is taking much longer than most other requests, I can spot it and find the problem much more quickly. The second displays the distribution of HTTP request durations, allowing me to visualize how frequently requests fall within different response-time ranges. These additions to my metrics provide a more detailed understanding of the HTTP requests that are being sent through my system. This allows me to better identify any security or performance issues that may arise within the system much more quickly than my regular HTTP metric panel could allow me. 

![New Panels](jwt-pizza-service/newGrafanaPanels.png)
steps:
1. create new branch
2. 
3. 

## What did I learn?
