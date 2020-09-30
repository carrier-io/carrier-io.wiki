# JIRA

Click on Jira integration on the config project page.
You need to set up the necessary fields, such as Jira URL, Login/Password, Jira project.
You can click Test button to verify that you have provided a valid information and then click Save button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Jira_integration.png)

Optional Jira configuration will be saved in secrets. There you can modify any parameter (see screenshot below)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Jira_optional_config.png)

List of the available parameters:

`check_functional_errors` - Perform analysis by functional error False or True (Default: True)

`check_performance_degradation` - Perform analysis compared to baseline False or True (Default: True)

`check_missed_thresholds` - Perform analysis by exceeding thresholds False or True (Default: True)

`performance_degradation_rate` - Minimum performance degradation rate at which to create a JIRA ticket (Default: 20)

`missed_thresholds_rate` - Minimum missed thresholds rate at which to create a JIRA ticket (Default: 50)

`assignee` - Jira id of default assignee

`labels` - Comaseparated list of lables for ticket

`watchers` - Comaseparated list of Jira IDs for watchers

`jira_epic_key` - Jira epic key (or id)

To enable Jira reporting you should check Jira checkbox in the test planner

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Enable_jira.png)

