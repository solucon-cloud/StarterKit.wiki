# Getting started with SOLUCON Rest-API

This document defines and describes the application programming interface (API). All of the functionality is exposed via the API, in fact, even the web-interface is a HTML5 application (“AJAX”) that solely relies on the API outlined in this document with no additional features. With this full-featured coverage, the API allows for almost unlimited possibilies to integrate its features into third-party systems, interfaces and products.

The API is completely based on HTTP and follows a REST architecture, using JSON to encapsulate and serialize object data where applicable. This approach enables rapid integration of the API because of a simple, well-understood architecture and information content that can easily be read by both human beings and machines.

## Example API Usage
The REST API uses JSON as the underlying data serialization mechanism, because JSON is a quick, easy-to-read and fast technology. Parsers and encoders are available for virtually all programming languages and of course it’s the native way to express objects in Javascript, which is the major target of in-browser applications.

The following example includes basic code in Python to show a fully function API session. The code can be literally re-used if Python is the language of choice, or just be taken as a further explanation of how to use the API. For Python, we include the HTTP and JSON libraries:

```Python
import httplib
import json
```

The API follows a session model, which means that for all transactions, you must first create a session with the SOLUCON platform as a context for the following API requests. All session requests must be directed to http://api.cospace.de or https://api.cospace.de, which serves as a “load-balancing” name for individual API servers within the platform.

The GET /api/session call returns the session ID (sid) and the responsible server for this session. Further requests within this session must be addressed to this server only, because only this server has knowledge about the session data. This mechanism ensures a load-distribution between multiple API serving nodes in the cospace system. The sid and server information will also be sent by the server in form of HTTP cookies. Further requests within the session rely on re-transmitting sid to the server via the Authorization: Bearer <sid> header, via sid cookie, or it may be given as a sid URL parameter.