# Welcome to the README for Judith - The Logging Lambda

The objective of this repository is to provide a utility to write logs from external services into our AWS environment. 

## How to Use for External Services
*Judith logging lambda requires an aws bearer token as authorization*

For each message sent to AWS via Judith, the following information can be logged:
1. Log state - IE ERROR, INFO, DEBUG etc
2. Log message - This is the main body of the message to be logged 
3. Route - The tool using the lambda, for example Power Automate, or more specific like 'Upload To EMI' 
4. Journey ID - An ID to identify where the error has occured.

The lambda is triggered via an http request, and can be triggered from anywhere that allows http request calls:

```python
import requests

url = {base_url}/dev/external_logger/insert
body = {
    "state": "INFO",
    "message": "THIS IS A TEST MESSAGE",
    "route": "TEST_ROUTE",
    "journey_id": "TEST_JOURNEY_ID"
} 

headers = {
    "Authorization": "Bearer {INSERT BEARER TOKEN HERE}"
}

post_log = requests.post(url, body = body, headers = headers)
```

These logs are then displayed in AWS Log Analytics. 

[Base Query for Viewing Logs in AWS Log Analytics](https://545009841022-tntml7q7.eu-west-2.console.aws.amazon.com/cloudwatch/home?region=eu-west-2#log-analytics?active=%7E%27a&a.id=%7E%27dc48acdd-d4e8-4fbd-adb5-1443496c599c&a.pos=%7E%270&a.label=%7E%27Monitor*20All*20External*20Logs&a.type=%7E%27query&a.query=%7E%27SOURCE*20*22*2faws*2flambda*2fJudithLoggingDev-JudithLo-LoggingLambdadevLoggingL-sORsIaD3sxes*22*20START*3d-12h*20END*3d0s*20*7c*0afields*20*40timestamp*2c*20level*2c*20message*2c*20external_route*2c*20journey_id*2c*20lambda_request_id*0a*7c*20filter*20ispresent*28message*29*20and*20message*20*21*3d*20*22*22*0a*7c*20sort*20*40timestamp*20asc*0a*7c*20limit*2010000&from=%23logsV2%3Alogs-insights%3FqueryDetail%3D~(end~0~start~-3600~timeType~'RELATIVE~unit~'seconds~editorString~'~queryId~'~source~(~'*2faws*2flambda*2fJudithLoggingDev-JudithLo-LoggingLambdadevLoggingL-sORsIaD3sxes)~logClass~'STANDARD))






