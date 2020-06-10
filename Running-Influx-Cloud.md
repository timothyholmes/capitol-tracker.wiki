Influxdb 2.0 Cloud is our backend databases. We're going to run the db, set up a bucket, and create an access key.

You must have Docker to follow this guide.

### Run the DB

```
docker run --name influxdb -p 9999:9999 quay.io/influxdb/influxdb:2.0.0-beta
```

### Initial setup

Go to http://localhost:9999/ and follow the prompts for initial user set up. Buckets are basically the databases in SQL-speak, and the organization is the parent of all your buckets. We will use IDs to reference these, so what you name them doesn't matter.

### Navigating the UI

Once you complete the initial setup, you'll see this screen. Your buckets are located under "data" on the left hand nav.

I typically just delete the initial bucket and create a new one to ensure influx didn't insert any test data in the initial setup.

Now you should have an organization and a bucket. Next we need to make an auth token for our app. On the `Data` screen there's a `Tokens` tab, use this to create a token with appropriate access.

### Gathering env vars

We need information about everything we set up to run the api server. To get the org id, click the `Client Libraries` tab on the `Data` screen. Select python and you'll get a pop up. Your org ID is in the `Initialize the client` code block as `org =`. Copy and save for later.

Next we need to get our bucket id. Go in the terminal and use the influx command line.

```
docker exec -it influxdb /bin/bash
influx -t PUT_A_VALID_TOKEN_HERE -o PUT_YOUR_ORG_NAME_HERE bucket list
```

You'll see a list of buckets, grab the ID of the bucket our app will use.

### Running the app

Now that you have all of the ids, you can start the backend app.

Here's an example start up string

```
INFLUXDB_HOST=http://localhost:9999 \
INFLUXDB_TOKEN=iLaNVEgsozy00H0k32eKFS5cmLIgJ1As2QCsH7NrsVV7IfWoe8f_ptxzeXyHAJ7jefusivlyGLnnhhYXvCJy-Q== \
INFLUXDB_ORG=05d3ddc654a5d000 \
INFLUXDB_BUCKET=05d3de9089e5d000 \
API_PORT=5000 \
API_HOST=localhost \
poetry run python server/main.py
```

If you can hit localhost:5000/v1/poll-data and get an empty array, then you're all set up. Use the worker routes to initialize some poll data.