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
As it is clear that there is a lot of overlap between Open Telemetry and all that we
have learned in class about observability, metrics, and logs, I wanted to expand upon those topics and find out what other information could be gleaned from my existing metrics and what functionalities OTel could add to them. Some of the more interesting aspects of OTel and observability in general include _metric summaries_ and _exemplars_. These functionalities expand upon basic metrics/logs and allow developers to understand the distribution of measurements over time or to connect certain measurements to a specific event/trace.

| New Function | Purpose | Difference from Normal Metrics |
| --- | --- | --- |
| Summary | Demonstrates distribution statistics | Includes a timestamp when the value was sampled, a sum of the values, an independent set of Attribute name-value pairs, and a set of quantile values (see experiment). |
| Exemplars | // | // |

* what is so great about it, how it can be used in my projects

## Current State of Art / Connections to the Course / Security Considerationss

## Experiment

## What did I learn?
