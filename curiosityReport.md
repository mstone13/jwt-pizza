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

Another important standard of OTel that should be noted actually includes the basic building blocks of metrics: Metric Points. OpenTelemetry describes the different fields that different metric points can utilize, some of which are seen in my own JWT Pizza metrics, and others that are not that I plan to experiment with.

| Metric Point Type | Purpose | Contains | Used in JWT Pizza? |
| --- | --- | --- | --- |
| Sums | Utilized to understand the context in which the sum was calculated| Includes a set of data points, with an independent set of Attribute name-value pairs, a numeric value representing the type of sum, and a time window.| Yes |
| Gauge | Represents a value at a particular point in time| Contains an independent set of Attribute name-value pairs, a sampled value, a timestamp of when the value was sampled| Yes|
| Histogram | Conveys a population of recorded measurements in a compressed format| Includes an independent set of Attribute name-value pairs, a time window, a count, a sum, and (optionally) a min/max value| No |

## Experiment
As observability and metrics have constituted a large part of the JWT project recently, I wanted to add upon my existing metrics to improve what exactly I can learn about my system while it is running. As my metrics stand now, I am able to see numbers over time and I am alerted when one of the metrics reaches or exceeds a set limit. For my experiment, I will create a plan for Open Telemetry standards that would be especially beneficial to my JWT Pizza System. I will also compare my current metrics implementation against the OTel standardizations and find potential improvements in my own system. Especially moving forward with Chaos and Penetration testing, these improved metrics could prove extremely beneficial to the head of the JWT Pizza Factory. 

As I researched the specifics of the OTel metrics standardizations, I compared what is expected by OTel to what I currently have implemented in my own system. Besides some slight naming differences, one of the biggest differences caught my attention--total vs. distribution. For example, the HTTP request latency metrics in my current project are demonstrated as a total over time. I am able to see exactly how many requests were made at a certain time. While this can be useful for smaller systems (as mine is), more complicated systems require more information from their metrics. One OTel functionality that is especially useful is a Histogram, which would record the duration of individual requests and group the observations into buckets. As it is now, the accumulated latency does not demonstrate the individualistic information of the requests and how the latency is distributed across requests. 

To experiment with these new metrics so that my metrics could come closer to the OTel standards, I added time-based request duration buckets and a histogram to record individual HTTP request durations across said buckets. Then, I added two new buckets to my Pizza Grafana Dashboard. The first displays the 95th percentile of HTTP request duration over time. This makes it much easier to see the response time below which approx. 95% of requests are being completed. If a certain request is taking much longer than most other requests, I can spot it and find the problem much more quickly. The second displays the distribution of HTTP request durations, allowing me to visualize how frequently requests fall within different response-time ranges. These additions to my metrics provide a more detailed understanding of the HTTP requests that are being sent through my system. This allows me to better identify any security or performance issues that may arise within the system much more quickly than my regular HTTP metric panel could allow me. 

![New Panels](./newGrafanaPanels.png)
#### Experiment steps:
1. Build off of previously implemented metrics (I created a new branch labelled 'OTelMetrics') 
2. Choose request duration bucket times
3. Record each request's duration during metric collection
4. Include histogram's tracked information in metrics output
5. Create new HTTP panels ('HTTP Request Duration Distribution' and 'HTTP Latency')
```
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_request_duration_seconds_bucket[5m])
  )
)
```
```
sum by (le) (
  rate(http_server_request_duration_seconds_bucket[5m])
)
```
7. Compare new panels to original latency metric!

#### Other differences between my metrics implementation and OpenTelemetry standards:
- OTel encourages including many attributes when describing measurements. My metrics, while useful, don't provide much additional context outside of where the metric originated.
- Naming conventions. Most of the metric names in my implementation do not match OTel standards. For example, my metric name 'pizza_http_latency_total' would become 'pizza.http.server.request.duration'. Implementing this change would at least make it simpler for others who utilize OTel standards to more quickly understand what the panel represents.
- Interestingly, OTel separates resource information from individual metric measurements, while my implementation attaches the source attribute to identify my own application. It seems that OTel provides a much more structured way to identify the application giving the metrics as well as the service utilized for collecting them.

## What did I learn?
Honestly, I learned that there is a lot more that can be done with metrics than I knew while implementing metrics for my JWT project. There is still a ton more that I don't know about even after researching the topic and bringing it to life in my Grafana dashboard. I am especially curious to see how much larger organizations utilize much more detailed and complex metrics in their own systems. It is so important to keep the balance between ensuring the system is working correctly in production while not using too many resources to track so many metrics. From this experiment, my understanding of the importance of observability was also broadened. It's not just enough to know that my application is running--I need to know _why_ it works, exactly what is going wrong when it inevitably does, and how I can fix it quickly. Most importantly, standardization of metrics is necessary especially for applications that may run across multiple services, containers, platforms, etc. Just like basic coding standards, OpenTelemetry allows for generalized standards for metrics. Developers and teams over all kinds of systems will be able to easily understand the metrics, utilize a consistent metrics language, and bring about more reliable applications. 

## References
- [What is OTel](https://opentelemetry.io/docs/what-is-opentelemetry/) - Basic OTel Introduction
- [OTel Metrics Data Model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#exemplars) - Metrics Data Model
- [Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/system/system-metrics/?utm_source) - Official documentation for OTEl Standards
- [More OTel Intro](https://medium.com/@greptime/what-is-opentelemetry-an-introduction-for-beginners-16035b212014) - More OTel Introduction
