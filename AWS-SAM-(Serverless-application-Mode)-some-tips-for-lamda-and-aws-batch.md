## SAM Tips:
#### Start Docker Server on local-host
#### Install AWS SAM packet
#### Enable aws-vault to make sure have resource access permission
  $ aws-vault exec --assume-role-ttl 1h dev
#### Enter into Python3 environemnt
  $ source ~/virtualenvironment/mypython3/bin/activate
#### Go Lambda function folder, make sure template.yaml be there
#### Config right jar package name and hander name in template.yaml
#### Build lambda function to generate proper Jar package
#### Using local invoke - this method can input a event input data to handler (for example, function name is XXLamdaFunction in template.yaml file
  $ sam local invoke XXLamdaFunction -e event-data.json  -n env-var.json
#### Using API-Gateway method (Note: API method don't support -e event-data.json)
  $ sam local start-api -n env-var.json

## Lambda with Spring (support Spring annotation, like @Component, @Autowired)
  - https://www.ccampo.me/java/spring/aws/2016/11/27/spring-aws-lambda.html
  - https://github.com/ccampo133/spring-aws-lambda/tree/master/example

## Lambda with Spring-Boot (support spring controller)