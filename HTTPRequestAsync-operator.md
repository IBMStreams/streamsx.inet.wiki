# HTTPRequestAsync operator proposal
# Goal
A new operator that supports all HTTP 1.1 request methods (GET, POST, PUT, DELETE, etc.) and is designed to work well with HTTP(S) REST services in asynchronous manner.

# Issues
* Streaming pipelines as well as other streams applications are required to perform HTTP/REST calls to external services (such as alerting or activating external systems) and yet, avoid back pressure. The asynchronous call approach can make those requests possible without blocking the thread. The responses will be handled as callbacks, in asynchronous manner when they arrive. 