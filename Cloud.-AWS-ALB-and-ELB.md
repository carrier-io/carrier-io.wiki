## Instance Example 
### For example, we will use Grafana (port:3000) and Ubuntu.
1. Create Instance (Choose Ami: Ubuntu Server 18.04 LTS)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_2.png)
2. Choose Instance Type (t2.micro)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_3.png)
3. Configure Instance Details (Network: Choose Default VPC, Auto-assign Public Ip: Enable)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_4.png)
4. Skip **Storage** and **Tags** steps
5. Configure Security Group (Create new security group with some rules: 3000 port for our Grafana)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_5.png)
6. On Review stage click **Launch** and create or use your own key pair.
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_6.png)
7. Right click on you instance ---> **Connect**
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_7.png)
8. Copy this example:                             
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_8.png)
9. Paste this example to your SSH client with your path to key (that you created on step 6)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_9.png)
## Grafana installation:
1. ``wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -``
2. ``sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"``
3. ``sudo apt update``
4. ``sudo apt install grafana -y``
5. ``sudo systemctl start grafana-server``
6. ``sudo systemctl status grafana-server`` --- Make sure you have same output:

![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_10.png)

##### You can check your Grafana from your browser (by typing your public IP or public DNS and Grafana port)
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_11.png)

# Application Load Balancer
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_1.png)
1. Choose **Application Load Balancer**
2. Put LB name, Add listener (our 3000 port for grafana), Add our default VPC (that we use in step 3 in instance installation), Add 2(required) Availability Zones ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_12.png)
3. Skip Configure Security Settings 
4. Select our Security Group that we configured in step 5 ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_13.png)
5. Put TG name and our port ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_14.png)
6. Add our Instance ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_15.png)
7. Wait when Application Load Balancer State turned to **Active**
8. Go to your browser and put LB DNS name and port

![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_16.png)
   
# Network Load Balancer
![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_1.png)
1. Choose **Network Load Balancer**
2. Put LB name, Add listener (our 3000 port for grafana), Add our default VPC (that we use in step 3 in instance installation), Add 2(required) Availability Zones ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_17.png)
3. Skip Configure Security Settings 
4. Put TG name and our port ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_18.png)
5. Add our Instance ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_19.png)
6. Wait when Application Load Balancer State turned to **Active**
7. Right click on you LB ---> **Edit attributes** ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_20.png)
8. Click **Enable** Cross-Zone Load Balancing and wait 1 minute
   
   ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_21.png)
9.  Disable this Cross-Zone and again wait 1 minute 
    
    ![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_22.png)
10. Go to your browser and put LB DNS name and port 

![](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/APP_NET_LB_23.png)