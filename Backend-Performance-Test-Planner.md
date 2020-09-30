# Backend Test Planner

To set up a performance test navigate to the backend test planner page in the left menu and click Add button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Backend_test_planner.png)

Fill the necessary fields to set up a test. There are several sections in test planner (see screenshots below).

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Backend_Test_Planner_form.png)

1. Test details. Here you can set test name and test runner (JMeter or Gatling). 
Also you can specify how many test agents (parallel load generators) you need to run a test.

2. Test artifacts. Here you have two options. First - upload zip archive with your test and additional files, such as csv, custom scripts.
Second - specify git repository with your tests. If it is private repo you can set login/password or ssh key to clone the repo.
Also, in this section you can specify entry point for your test (jmx file name - for JMeter or simulation name for Gatling).

3. Reporting. Here you can choose all necessary report types.
For some of them (Jira, RP, Email) you have to configure integration on the config project page.

4. Script params. Here you can set parameters for your JMeter script (-J variables) or Gatling simulation (-D variables). 

5. Runner customization. You can extend default Perfmeter and Perfgun containers with custom plugins. 
You need to upload customization to the artifacts and specify bucket and file name. 
Then you need to specify path in docker container where customization will be saved.

6. Test runner environment variables. Here you can specify all necessary environment variables for Perfmeter or Perfgun container. 
For example, `JVM_ARGS=-Xms2g -Xmx4g` and `mounts={"/opt/benchmark/data/": "/home/carrier/"}`.

7. Distribution environment variables. Here you can specify environment variables for Control tower container. 
For example, REDIS_DB, release_id.

After that click save button (it is recommended to save your test configuration every 2 minutes to avoid session expiration).
You will be redirected to the Backend test planner page. Here you can click Play button to run the test or check 
a docker command which can run the test remotely

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Run_Backend_Performance_Test.png)