Installation Instructions Here

# Create Your Admin User
- Start the node api
- Using Postman, create your first sysadmin user
  - POST /register
    {
	"userId":"sysadmin@saas-product.com",
        "pwd":"dino",
        "plan": "sysadmin",
        "adminPassword":"12345",
        "account_type":"user",
        "first_name":"Adam",
        "last_name":"Arthur"
    }

# Set your Stripe Development Key in the .env file

# Create your default Stripe plans
- Using Postman, call /administration/plans/getPlans
  - This will trigger a sync between the plans defined in code and Stripe