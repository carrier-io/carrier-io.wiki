# Report Portal

Currently we have integration with only Report Portal 4.x versions.

Click on RP integration on the config project page.
You need to set up the necessary fields, such as RP URL, Authentication token, RP project.
You can click Test button to verify that you have provided a valid information and then click Save button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/RP_integration.png)

Optional RP configuration will be saved in secrets. There you can modify any parameter (see screenshot below)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/RP_optional_config.png)

List of the available parameters:

`check_functional_errors` - Perform analysis by functional error False or True (Default: True)

`check_performance_degradation` - Perform analysis compared to baseline False or True (Default: True)

`check_missed_thresholds` - Perform analysis by exceeding thresholds False or True (Default: True)

`performance_degradation_rate` - Minimum performance degradation rate at which to create a launch (Default: 20)

`missed_thresholds_rate` - Minimum missed thresholds rate at which to create a launch (Default: 50)

`rp_launch_name` - Name of a launch in ReportPortal to send results to


To enable RP reporting you should check RP checkbox in the test planner

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Enable_RP.png)

