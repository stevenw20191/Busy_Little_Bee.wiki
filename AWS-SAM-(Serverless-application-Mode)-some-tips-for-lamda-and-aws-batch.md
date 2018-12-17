# Using local invoke - this method can input a event input data to handler
sam local invoke GlLamdaFunction -e event-data.json  -n env-var.json

#Using API-Gateway method
sam local start-api -n env-var.json -e event-data.json