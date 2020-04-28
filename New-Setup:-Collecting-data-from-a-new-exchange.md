Setting up a new exchange has 3 main components to it:
* Spinning up a service
* Generating a config
* Adding the exchange name to the workflow

### Spinning up a Service
Spinning up a NEW service is currently a 3 step process:
* Create a new cluster service in AWS
* Create an exchange config file
* Deploy to production, creating new tasks.

#### Creating the Cluster Service
* On the AWS portal go to the [Amazon ECS Page](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters)
* Select Clusters and click on the [cryptostore cluster](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters/cryptostore/services)
* Under the services tab, click "Create"
* Configure service - Use Defaults if not provided here:  
    * Launch type: Fargate
    * Task Definition: cryptostore-null
    * Launch type: Fargate
    * Revision: latest
    * Cluster: cryptostore
    * Service Name: `enter the exchange name in lowercase`
    * Number of Tasks: 1
* Configure network
    * Cluster VPC: vpc-2ff7c455 | Cryptostore
    * Subnets: Choose the first two (us-east-1a and us-east-1b)
    * Disable service discovery integration
* Create the Service

### Generating a config
* Create a config file in the [config folder](../tree/production/config) named "exchange_name.yaml"
* An example config for "bitmex.yaml" looks like:
```
exchanges:
    BITMEX:
        retries: -1
        l2_book:
            symbols: [XBTUSD, ETHUSD]
            book_delta: true
        trades: [XBTUSD, ETHUSD]
        ticker: [XBTUSD, ETHUSD]
        open_interest: [XBTUSD, ETHUSD]
        funding: [XBTUSD, ETHUSD]
```
* Note that not all data types are available for each exchange. For a limited overview of what is available see the cryptofeed demo [here](https://github.com/bmoscon/cryptofeed/blob/master/examples/demo.py)
* REQUIRED: Test config changes locally

### Modify the Workflow
* Navigate to the aws.yml file found [here](https://github.com/quantfolio-ai/cryptostore/blob/production/.github/workflows/aws.yml) 
* Add the exchange name to active_exchanges on lines [40](https://github.com/quantfolio-ai/cryptostore/blob/production/.github/workflows/aws.yml#L40) and [50](https://github.com/quantfolio-ai/cryptostore/blob/production/.github/workflows/aws.yml#L50).
* When this is committed, Github will now spin up the desired config on the AWS service 

### Commit the code and kick off the deployment
* Commit the files 'config/your_exchange.yaml' and '.github/workflows/aws.yaml'
* Push to the 'production' branch on github

### Set up aggregation
* Any time EXCHANGE is referenced below, it refers to the name of the exchange, in all caps.
* You will need to set up a crawler in AWS Glue to generate the schema for the data so it can be aggregated:
1. Go to the [AWS Glue Crawler Creation Page](https://console.aws.amazon.com/glue/home?region=us-east-1#addCrawler:)
1. For Name, enter "QF_Historical_EXCHANGE_Crawler", replacing EXCHANGE with your exchange.
1. Crawler source type is "Data stores", which is likely already selected for you.
1. For each feed you are getting from the exchange, you will do the following:
    1. Data store is 'S3'
    1. Crawl data in a 'Specified path in my account'
    1. For the path, there should be a folder icon to the right. Click it to select. The path should be of the form "s3://quantfolio-ai-data-collection/EXCHANGE/FEED".
    1. Click 'Next'
    1. If you have more feeds to add, select "yes" on "add another data store". Otherwise leave the default of "no".
    1. Click 'Next'
1. Select "Choose an existing IAM-Role"
1. Choose an existing IAM role, "AWSGlueServiceRole-quantfolio-glue-historical-crawler"
1. Click Next
1. Frequency should be the default, "Run on demand"
1. Click Next
1. Database is "quantfolio-cryptostore-historical-data"
1. (IMPORTANT) Prefix, use the exchange followed by THREE underscores, "EXCHANGE___"
1. Open Grouping behavior for S3 data, and check the box "Create a single schema for each S3 path"
1. Click Next
1. Click Finish
1. Find your crawler in the list and click on it.
1. Click "Run Crawler"

### Debugging
* All actions are carried out by github, so you'll find the logs for the run in the [github actions page](https://github.com/quantfolio-ai/cryptostore/actions)
* If you need to fix something in the config, simply change and push to the branch.
* If you need to re-run the actions after correcting something in AWS, you can touch and redeploy, or re-run the actions directly if you have permissions to do so. (Note: You will need to drill down in to the action to expose that option... it's hidden)