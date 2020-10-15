Logs.

Serilog is used. 
For dev => to the file in local macnine. Settings in appsetting.development.json.
For qa => to the aws cloudwatch. IAM credentials has to be set via AWS explorer. Basic path for credentials: C:\Users\DrVoo\.aws. (this is shared AWS credentials file) Settings in appsetting.qa.json. QA loggin works fine locally.