# SMTP

Click on SMTP integration on the config project page.
You need to set up the necessary fields, such as SMTP host, SMTP port, SMTP Login/Password.
You can click Test button to verify that you have provided a valid information and then click Save button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/SMTP_integration.png)

Task for email notifications will be created automatically with default optional parameters in env vars. You can modify them if needed.

List of the available parameters:

`error_rate` - Minimum functional errors rate at which to set test status to Failed (Default: 10)

`performance_degradation_rate` - Minimum performance degradation rate at which to set test status to Failed (Default: 20)

`missed_thresholds` - Minimum missed thresholds rate at which to set test status to Failed (Default: 50)

To enable Email reporting you should check Email checkbox in the test planner and specify comaseparated list of emails

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Enable_smtp.png)

