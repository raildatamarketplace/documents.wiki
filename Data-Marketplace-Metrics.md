Data Marketplaces are growing in number and scope of the data sources they contain.
But what sorts of metrics should a data publisher be aware of before they commit their data source?
Note: These metrics are API-specific, other solutions may use different technologies or approaches. 

## Volume: Requests per minute (RPM) in total
This is the maximum number of requests per specific time period that each data source can cope with (without degrading or failing). 
Note: sometimes Requests per Second (RPS) is also used, especially in high throughput scenarios.

## Volume: Requests per minute / second (RPM) per Data Consumer
This is the maximum number of requests that can be allocated (e.g. throttled) to each Data Consumer. This can only be equal to or less than the Volume total [see above].

## Availability: Percentage service uptime 
This is the amount of time the data source is guaranteed to be available (even if historically it has been available for longer), regardless of the volume of requests.
Data Publishers need to realistically consider how much time they would need to fully restore their service in the event of a disaster / complete system failure – a metric known as the Recovery Time Objective (RTO).
e.g. a 99.99% availability SLA means the service can only be down for a maximum of 4 minutes & 22 seconds a month - https://uptime.is/99.99 

## Payload (Average) data in response in Kb
This is the average size of the data delivered in each successful response, message or download over a given time period (e.g. a week, month, etc.).

## Payload (Total) data in response in Kb (or Gb)
The total amount of data delivered in each successful response, message or download over a given time period (e.g. a week, month, etc.).

## Latency: Average in milliseconds
Latency is the total time a data source takes to respond to a request. This is calculated from the time the data consumer’s system makes the request to the moment the data starts to be received.
An average of this latency over a given time period (e.g. a week, month, etc.) should be calculated regardless of the volume of requests.
Note: Every system or gateway the data passes through can add more latency to a request and a response.

## Latency: Maximum in milliseconds
Often Data Sources vary in their latency depending upon a number of factors (e.g. volume, back-end system demands, etc.) therefore it is very useful to know what is the expected maximum time each data source could take to respond. For example, so that the Data Marketplace does not flag an error if a data source occasionally takes much longer to respond that its average latency time.

## Failures: Errors in percentage 
The number of requests that have an error rather than a successful response, over a given time period (e.g. a week, month, etc.)


***

Author: Hayden Sutherland