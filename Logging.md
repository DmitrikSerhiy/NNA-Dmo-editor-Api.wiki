## Local

### development 
uses standart Serilog file sink. Logs are stored in rolling file in C/Logs/NNA
### QA 
uses Serilog to cloudwatch sink. Serilog looks for credentials in user/.aws/credentials files.

## EC2

### QA 
uses the same Serilog to cloudwatch sink but credentials are stored in IAM role for EC2 instance. Role: custom_role_for_instances_in_beanstalk. Setup/change via beanstolk conficuration (look at security tab).


