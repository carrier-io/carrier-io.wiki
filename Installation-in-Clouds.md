### Installation in Clouds

1) Install docker on your local machine
2) Run the docker command:

``
docker run -it -v /var/run/docker.sock:/var/run/docker.sock -p 1337:1337 getcarrier/installer:2.5
``

3) Open http://localhost:1337/ in your browser  

## AWS installation

In Cloud section click AWS button

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/AWS_installation.png)

You will be redirected to the AWS configuration page

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/AWS_configuration.png)

You need to specify some required parameters (Access Key, Secret Access Key and AWS key pairs)

Then you need to choose AWS region where carrier will be deployed and specify EC2 settings (CPU/memory/disk)

Also, for security reasons, it is recommended to set some optional parameters like Rabbit/InfluxDB password.

After all configuration is done you can click install button. 
You will be redirected to the status page, where you can see progress bar and some logs.
Wait till "Installation is complete" message in the logs.


## GCP installation

In Cloud section click GCP button

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/GCP_installation.png)

You will be redirected to the GCP configuration page

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/GCP_configuration.png)

You need to specify some required parameters (GCP Account name and GCP credentials.json file)

Then you need to choose GCP region where carrier will be deployed and specify VM settings (CPU/memory/disk)

Also, for security reasons, it is recommended to set some optional parameters like Rabbit/InfluxDB password.

After all configuration is done you can click install button. 
You will be redirected to the status page, where you can see progress bar and some logs.
Wait till "Installation is complete" message in the logs.


## Azure installation

In Cloud section click Azure button

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Azure_installation.png)

You will be redirected to the Azure configuration page (may take up to 5 seconds)

At the top of the page you can find Warning massage. To continue installation you need to sign in to Azure account using your browser 

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Azure_login.png)

After that you can close Azure sign in page and continue installation

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Azure_configuration.png)


You need to choose Azure region where carrier will be deployed and specify VM settings (CPU/memory/disk)

Also, for security reasons, it is recommended to set some optional parameters like Rabbit/InfluxDB password.

After all configuration is done you can click install button. 
You will be redirected to the status page, where you can see progress bar and some logs.
Wait till "Installation is complete" message in the logs.



