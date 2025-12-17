Challenge ID: CH1  
Target URL: http://127.0.0.1:8001
Finding Summary:  Authentication Bypass via Missing Password
Detection Method: Change GET method to POST method and add the headers(json) and then give json format {"username" : "admin" }.
Template File: ch1.yaml

Challenge ID: CH2  
Target URL: http://172.16.13.89:8002  
Finding Summary: Path Traversal Leading to Arbitrary File Read  
Detection Method:  
Sent a GET request to the `/download` endpoint with the `file` parameter
set to an absolute path (`/tmp/files/secret.txt`). The application joined
the user-supplied path without proper validation and returned the file
contents with HTTP 200 status, confirming arbitrary file read via path
traversal.
Template File: ch2.yaml


Challenge ID: CH3  
Target URL: http://127.0.0.1:8003  
Finding Summary: Broken Object Level Authorization (BOLA) in Orders API  
Detection Method:  
Sent a GET request to the endpoint `/api/orders/1` with an arbitrary
`Authorization` header value (`fake-token`). The application returned
order details with HTTP 200 status without validating user identity or
ownership. Changing the order ID allows access to other users’ orders,
confirming Broken Object Level Authorization.
Template File: ch3.yaml


Challenge ID: CH6  
Target URL: http://127.0.0.1:9020  
Finding Summary: State Machine Bypass via Improper Workflow Enforcement  
Detection Method:  
Accessed the `/init` endpoint to initialize a session and obtain a valid
session cookie (`sid`). Without calling the `/advance` endpoint, directly
accessed the `/commit` endpoint. The application returned privileged
response data even though the required workflow step was skipped,
confirming a state machine / workflow bypass vulnerability.
Template File: ch6.yaml
