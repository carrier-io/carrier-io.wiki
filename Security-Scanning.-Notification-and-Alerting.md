# Supported reporting facilities

Carrier Security Scanning support a number of different ways to report issues (findings) from DAST/SAST.

* HTML file - Carrier can create HTML report
```yaml
  html_report: true           # do you need an html report (true/false)
```
* XML (JUnit) file - Carrier can create XML JUnit-like report
```yaml
  junit_report: true          # do you need an xml report (true/false)
```
* ReportPortal - Carrier can report to [ReportPortal.io](https://reportportal.io) instance
```yaml
  reportportal:               # ReportPortal.io specific section
    rp_host: https://rp.com   # url to ReportPortal.io deployment 
    rp_token: XXXXXXXXXXXXX   # ReportPortal authentication token
    rp_project_name: XXXXXX   # Name of a Project in ReportPortal to send results to
    rp_launch_name: XXXXXXX   # Name of a Launch in ReportPortal to send results to
```
* Jira - Carrier can create Jira tickets
```yaml
  jira:
    url: https://jira.com          # Url to Jira
    username: some.dude            # User to create tickets
    password: password             # password to user in Jira
    project: XYZC                  # Jira project ID
    fields:
      assignee: some.dude          # Jira id of default assignee
      issue_type: Bug              # Jira issue type (Default: Bug)
      epic_link: XYZC-123          # Jira epic key (or id)
      labels: some,label           # Comaseparated list of lables for ticket
      watchers: 'some.dude, another.dude'  # Comaseparated list of Jira IDs for watchers      
      Story Points: some value     # Another custom field. Name or id can be used
```
* Emails - Carrier can send emails with HTML report and links to created Jira tickets
```yaml
  emails:
    smtp_server: smtp.office.com    # smtp server address
    port: 587                       # smtp server port
    login: some_user@example.com    # smtp user autentification
    password: password              # smtp user password
    receivers_email_list: 'user1@example.com, user2@example.com' # string with receivers list, separated ', '
    subject: some text              # email subject
    body: some text                 # email body (text or html)
    attach_html_report: True        # add report to attachments
    attachments: '1.txt, 2.pdf'     # mounted to /attachments folder (optional)
                                    # string attachments file names, separated ', '
    open_states: XYZ                # string with open states list of issues,
                                    # that will be shown in the email,
                                    # separated ', '. default [Open, In Progress]
```

Additionally, statistics and debug logs can be stored.

* InfluxDB - Carrier can send statistics to InfluxDB instance
```yaml
  influx:                           # Report stats to InfluxDB
    host: your_host.example.com
    port: 443
    path: some/path                 # Path to InfluxDB (if InfluxDB is behind Traefik)
    db: some_db                     # DB name
    ssl: true                       # Use SSL
    verify_ssl: true                # Verify SSL cert
    login: "some.login"
    password: "some.password"
```
* Loki - Carrier can send runtime logs to Loki instance
```yaml
  loki:                             # Send runtime logs to Loki
    url: http://loki.example.com/loki/api/prom/push
    username: "some.login"
    password: "some.password"
```

Please see example YAML configuration sections in [DAST](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-DAST)/[SAST](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-SAST) pages.
