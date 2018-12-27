#### Start Docker Server on local-host
### Install AWS SAM packet
### Enable aws-vault to make sure have resource access permission
  $ aws-vault exec dev
### Enter into Python3 environemnt
  $ source ~/virtualenvironment/mypython3/bin/activate
### Go Lambda function folder, make sure template.yaml be there
### Config right jar package name and hander name in template.yaml
### Build lambda function to generate proper Jar package
### Using local invoke - this method can input a event input data to handler
  $ sam local invoke GlLamdaFunction -e event-data.json  -n env-var.json
### Using API-Gateway method
  $ sam local start-api -n env-var.json -e event-data.json