# Introduction
Dynamic Application Security Testing will scan your deployed web application (live environment).

# Quick start
Here is minimal config to scan web application with ZAP and to get HTML report:
```yaml
dast: # Suite name
  # General configuration section
  test_type: "DAST"
  project_name: "My awesome project" # the name of the project used in reports
  target_host: scan.example.com          # host to scan (e.g. my.domain.com)
  target_port: 443          # port where it is hosted (e.g. 443)
  protocol: https         # http or https
  environment: "staging"   # literal name of environment (e.g. prod/stage/etc.)

  # Reporting configuration section (all report types are optional)
  html_report: true           # do you need an html report (true/false)

  # Scanners configuration section
  zap:                        # OWASP zap configuration
    scan_types: all           # types of vulnerabilities to scan (xss, sqli, all)
```

Example docker invocation:
```bash
docker run --rm -it --name=dast \
       -v /local/path/to/scan-config.yaml:/tmp/scan-config.yaml \
       -v /local/path/to/reports:/tmp/reports \
       -e debug=true -e report_name=dast_report \
       getcarrier/dast:1.0 -s dast
```

**Note**: parameter "-s" specifies suite from configuration file.

### Quick and easy scan
DAST image contains sample configuration file that can be used to run blind DAST scan against your application and generate html and xml report with some low hanging fruits.

To run it: start docker container and pass 5 config options and mount reports folder:

`host` - your application host (e.g. testme.example.com)

`port` - port your application is running at (e.g. 443)

`protocol` - http or https you are using

`project_name` - the name of your project will be displayed in reports

`environment` - name of environment you will be doing testing

`your_local_path_to_reports` - path on your local filesystem where you want to store reports from this execution

For example:

```bash
docker run -t -e host=localhost  -e port=443 -e protocol=https \
       -e project_name=MY_PET_PROJECT -e environment=stag \
       -v <your_local_path_to_reports>:/tmp/reports \
       --name=dusty --rm \
       getcarrier/dast:1.0 -s basic
```

Report is located in your `your_local_path_to_reports` folder

# Supported scanners
Carrier supports different scanners - internal (built-in) and external (third-party).

Built-in scanners:
* OWASP ZAP
* Nikto
* W3af
* AEM Hacker
* SSLyze
* Nmap
* Masscan

Third-party scanners:
* Qualys WAS

# Configuration
DAST is configured using YAML configuration that can be provided as a file or inside environmental variable CARRIER_SCAN_CONFIG.

Configuration file contains so-called "suites". Each suite describes separate scan: only one suite is used during scanning, multiple suites can be used to specify different scan types (e.g. scan different environment or scan with different scanner selection).

Suite consists of three major sections:
1. General configuration
2. Reporting configuration
3. Scanners configuration

Configuration sections for different modules (scanners, reporting) can be included only when needed.

Configuration file can include data from environmental variables. Example: $MY_VAR will include text from "MY_VAR" variable.

### Example

Here is an example full config:
```yaml
dast: # Suite name
  # General configuration section
  test_type: "DAST"           # test type (DAST or SAST)
  project_name: $project_name # the name of the project used in reports
  target_host: $host          # host to scan (e.g. my.domain.com)
  target_port: $port          # port where it is hosted (e.g. 443)
  protocol: $protocol         # http or https
  environment: $environment   # literal name of environment (e.g. prod/stage/etc.)
  min_priority: Major         # Min priority level to process vulnerability.
                              # default - Major
                              # possible: Trivial, Minor, Major, Critical, Blocker

  # Reporting configuration section (all report types are optional)
  html_report: true           # do you need an html report (true/false)
  junit_report: true          # do you need an xml report (true/false)
  reportportal:               # ReportPortal.io specific section
    rp_host: https://rp.com   # url to ReportPortal.io deployment 
    rp_token: XXXXXXXXXXXXX   # ReportPortal authentication token
    rp_project_name: XXXXXX   # Name of a Project in ReportPortal to send results to
    rp_launch_name: XXXXXXX   # Name of a Launch in ReportPortal to send results to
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
  influx:                           # Report stats to InfluxDB
    host: your_host.example.com
    port: 443
    path: some/path                 # Path to InfluxDB (if InfluxDB is behind Traefik)
    db: some_db                     # DB name
    ssl: true                       # Use SSL
    verify_ssl: true                # Verify SSL cert
    login: "some.login"
    password: "some.password"
  loki:                             # Send runtime logs to Loki
    url: http://loki.example.com/loki/api/prom/push
    username: "some.login"
    password: "some.password"

  # Scanners configuration section (you can use only what you need)
  sslyze: true                # set to `true` in order to scan for ssl errors
  nmap:                       # nmap configuration
    inclusions: T:0-1000      # ports to scan
    exclusions: T:80,443      # ports expected to be discovered 
    nse_scripts: ssl-date     # additional NSE scripts 
    params: -v -A             # additional NMAP params
  zap:                        # OWASP zap confutation
    scan_types: xss           # types of vulnerabilities to scan (xss, sqli, all)
                              # NOTE: ZAP supports authenticated scanning, see information in appropriate section
  masscan:                    # masscan configuration
    inclusions: 0-65535       # ports to scan
    exclusions: 80,443        # ports expected to be discovered
  nikto:                      # Nikto configuration
    # parameters for nikto to run with
    param: -Plugins @@ALL;-@@EXTRAS;-sitefiles;tests(report:500) -T 123x
  w3af:                       # w3af configuration
    # path to w3af configuraion within container
    config_file: /tmp/w3af_full_audit.w3af
  aemhacker:                  # AEM Hacker configuration
    scanner_host: 127.0.0.1   # IP of scanner instance
                              # needed for SSRF detection
                              # can be 127.0.0.1 (SSRF vulns will not be detected)
    scanner_port: 4444        # scanner port to use during SSRF detection
                              # to run SSRF detection this port must be accessible
                              # e.g. use docker run --publish 4444:4444 <...>
  # Qualys WAS integration
  # you will need to set QUALYS_LOGIN, QUALYS_PASSWORD and
  # QUALYS_API_SERVER to environment variables in order to make it work  
  qualys:
    # Qualys scan profile
    qualys_profile_id: SCAN_PROFILE_ID 
    # Qualys report temaple, probably we need to store example somewhere
    qualys_template_id: ID_OF_QUALYS_TEMPLATE 
    # Type of a scanner to use in Qualys
    qualys_scanner_type: INTERNAL | EXTERNAL 
    # In case you use INTERNAL you will need:
    qualys_scanner: NAME_OF_SCANNER
    # NOTE: Qualys WAS supports authenticated scanning, see information in appropriate section
```

# Running

To run Carrier DAST you need to start docker container.

Carrier DAST docker image: **[getcarrier/dast](https://hub.docker.com/r/getcarrier/dast)**

### Docker tags and versioning
* getcarrier/dast:**1.0** - Carrier DAST release version 1.0
* getcarrier/dast:**stable** - latest released version
* getcarrier/dast:**latest** - bleeding edge, not recommended for production

### Running docker container manually

Example docker invocation:
```bash
docker run --rm -it --name=dast \
       -v /local/path/to/scan-config.yaml:/tmp/scan-config.yaml \
       -v /local/path/to/reports:/tmp/reports \
       -e debug=true -e report_name=dast_report \
       getcarrier/dast:1.0 -s dast
```

Supported environmental variables:
* debug=true - enable debug outputs
* report_name=dast_report - HTML file name
* config_path=/path/to/config - path to YAML config file
* false_positive_path=/path/to/fpconfig - path to fpconfig file

### False positive filtering configuration
User need to fill `false_positive.config` file with hash-codes of false-positive issues and mount it to container
By default false_positive.config is in `/tmp` folder.
```
-v <path_to_local_folder>/false_positive.config:/tmp/false_positive.config
```
It is possible to specify path to config using `false_positive_path` environment variable. 
```
-e false_positive_path=/example_folder/example_false_positive.config
-v <path_to_local_folder>/false_positive.config:/example_folder/example_false_positive.config
```

##### Please note that default `scan-config.yaml` and `false_positive.config` are included in image for demo purposes.

### Authenticated scanning
ZAP and Qualys WAS support authenticated scanning.

To run authenticated DAST scan you need to provide selenium-like auth script with steps required to perform successful login into your application.

```YAML
  zap:                # Auth script and options are added after
    scan_types: all   # generic scanner configuration (zap or qualys)
    auth_login: 'jim@metacorp.com'  # Login
    auth_password: 'alohaowasp'     # Password
    auth_script:  # Selenium-like script. Commands supported: open, waitForElementPresent, type, click, clickAndWait
    - {command: open, target: 'https://target.example.com:443/', value: ''}
    - {command: waitForElementPresent, target: id=email, value: ''}
    - {command: waitForElementPresent, target: id=password, value: ''}
    - {command: waitForElementPresent, target: name=commit, value: ''}
    - {command: type, target: id=email, value: '%Username%'}
    - {command: type, target: id=password, value: '%Password%'}
    - {command: clickAndWait, target: 'name=commit', value: ''}
    logged_in_indicator: 'Hello, user'  # Indicates that session valid.
                                        # NOTE: not supported in Qualys WAS
    logged_out_indicator: 'Fill out the form below to login'  # Indicates that session is no longer valid.
                                                              # NOTE: not supported in Qualys WAS
    include:  # URLs to include in addition to target_host. NOTE: not supported in Qualys WAS
    - 'some_additional_url'
    exclude:  # URLs to exclude from scanning (example: logout link, password change form)
    - '.*logout'
    - '.*users.*account_settings'
```

### Jira configuration
There are some fields in a ticket that has default value:
- issuetype: Bug
- summary: `!default_summary`
- description: `!default_description`
- priority: `!default_priority`

Default values are taken from scanner report/output.

It is possible to remove default field from ticket by using `!remove` option:
```  
jira:
  description: !remove
```
It is possible to use default values to fill other ticket fields:
```  
jira:
  labels: !default_priority
  description: Some aditional text. !default_description. !default_summary
```
Also custom fields can be added to a ticket:
```  
jira:
  Story Points: some value
```
Custom field `name` can be used as well as field `id`.

#### Jira test
Use next command to create test ticket.
```
jira_check -s {test_name}
```
One test jira ticker will be created using config settings.
To delete test ticket use (use user and password to provide account that can delete tickets):
```
jira_check -s {test_name} -d TICKET_KEY -u user -p password
```

### Jenkins pipeline

Carrier DAST can be started inside Jenkins CI/CD pipeline.
Here is an example pipeline that will get configuration (fpconfig file) from GIT repository, scan the application and send report via email; logs are saved in Loki.

YAML config is directly embedded into Jenkinsfile (and passed to container via environmental variable).

It is assumed that:
* GIT repository contains DAST.fpconfig file (as well as DAST.jenkinsfile)
* Jenkins credentials contain entries for GIT, email and Loki.

```groovy
pipeline {
  // Pipeline triggers. Please run at least weekly
  triggers {
    cron("@weekly")
  }
  // Pipeline parameters
  parameters {
    string(name: "ENVIRONMENT", defaultValue: "stage", description: "Environment name")
    string(name: "HOST", defaultValue: "stating.example.com", description: "Target host")
    string(name: "PORT", defaultValue: "443", description: "Target port")
    string(name: "PROTOCOL", defaultValue: "https", description: "Target protocol")
  }
  // Agent to run pipeline on
  agent {
    label "docker"
  }
  // Pipeline options
  // We checkout configuration manually to ensure consistency
  // Please NOTE: some options depend on extra plugins
  options {
    buildDiscarder(logRotator(numToKeepStr: '20'))
    skipDefaultCheckout(true)
    disableConcurrentBuilds()
    disableResume()
    timestamps()
  }
  // Pipeline stages
  stages {
    stage("Init") {
      steps {
        // Settings
        script {
          // Project settings
          env.PROJECT_NAME = "MY-PROJECT" // Project name
          env.APPLICATION_NAME = "Awesome project" // Application name for display (in emails). Can be same as PROJECT_NAME - use "${env.PROJECT_NAME}"
          // Credentials
          env.GIT_USER_ID = "carrier-git" // Jenkins credential ID for user with git repository access
          env.EMAIL_USER_ID = "carrier-email" // Jenkins credential ID for user with email access
          env.LOKI_USER_ID = "carrier-loki" // Jenkins credential ID for user with loki access
          // Application settings
          env.TARGET_ENVIRONMENT = "${params.ENVIRONMENT}" // Environment name, such as "preprod"
          env.TARGET_HOST = "${params.HOST}" // Target host, such as "preprod.example.com"
          env.TARGET_PORT = "${params.PORT}" // Target port, such as "443" or "80"
          env.TARGET_PROTOCOL = "${params.PROTOCOL}" // Target protocol, such as "https" or "http"
          // GIT repository with configuration
          env.GIT_CONFIG_URL = "git@git.example.com:my-project/carrier-settings.git" // Git repository URL
          env.GIT_CONFIG_BRANCH = "master" // Branch in repository
          // Email settings
          env.EMAIL_LIST = "me@example.com, notme@example.com" // List of email addresses
          env.EMAIL_USER_VARIABLE = "\$EMAIL_LOGIN" // Full login if username in credentials is without domain, otherwise use "\$EMAIL_LOGIN"
          env.EMAIL_PASS_VARIABLE = "\$EMAIL_PASSWORD" // Variable used in credentials binding
          env.EMAIL_SERVER = "smtp.office365.com" // SMTP host, such as "smtp.example.com"
          env.EMAIL_PORT = "587" // SMTP port, such as "587"
          env.EMAIL_SUBJECT = "${env.PROJECT_NAME} ${env.APPLICATION_NAME} ${env.TARGET_ENVIRONMENT} DAST scanning #${env.BUILD_NUMBER} results" // Email subject line
          env.EMAIL_BODY = "The following application was scanned: ${env.APPLICATION_NAME} (${env.TARGET_ENVIRONMENT})" // Email body text
          // Carrier settings
          env.CARRIER_MIN_PRIORITY = "Major" // Lowest priority to report, one of "Trivial", "Minor", "Medium", "Major", "Critical", "Blocker"
          env.CARRIER_SCAN_NAME = "stage_dast" // Carrier scan name, such as "preprod_dast"
          env.CARRIER_DOCKER_IMAGE = "getcarrier/dast:1.0" // Carrier docker image, such as "getcarrier/dast:1.0"
          env.CARRIER_FP_CONFIG = "DAST.fpconfig" // File with false-positive configuration, such as "ORG-PROJECT_DAST_FP.config". Should be present in repository
          env.CARRIER_REPORT_NAME = "${env.PROJECT_NAME}_DAST_${env.CARRIER_SCAN_NAME}_${env.BUILD_NUMBER}" // Report file name, such as "ORG-PROJECT_DAST_preprod_1"
          env.CARRIER_NEED_HTML_REPORT = "true" // Generate HTML report
          env.CARRIER_NEED_JUNIT_REPORT = "true" // Generate JUnit XML file
          env.CARRIER_CONFIG_FILE_NAME = ""  // Not used, see below
          withCredentials(bindings: [
            usernamePassword(credentialsId: env.LOKI_USER_ID, passwordVariable: "LOKI_PASSWORD", usernameVariable: "LOKI_LOGIN")
          ]) {
            env.CARRIER_SCAN_CONFIG = """
              # Carrier scan configuration
              ${env.CARRIER_SCAN_NAME}:
                test_type: "DAST"
                project_name: "${env.PROJECT_NAME}"
                target_host: "${env.TARGET_HOST}"
                target_port: ${env.TARGET_PORT}
                protocol: "${env.TARGET_PROTOCOL}"
                environment: "${env.TARGET_ENVIRONMENT}"
                min_priority: "${env.CARRIER_MIN_PRIORITY}"
                html_report: ${env.CARRIER_NEED_HTML_REPORT}
                junit_report: ${env.CARRIER_NEED_JUNIT_REPORT}
                emails:
                  smtp_server: "${env.EMAIL_SERVER}"
                  port: ${env.EMAIL_PORT}
                  login: ${env.EMAIL_USER_VARIABLE}
                  password: ${env.EMAIL_PASS_VARIABLE}
                  receivers_email_list: "${env.EMAIL_LIST}"
                  subject: "${env.EMAIL_SUBJECT}"
                  body: "${env.EMAIL_BODY}"
                loki:
                  url: http://loki.example.com/loki/api/prom/push
                  username: "${env.LOKI_LOGIN}"
                  password: "${env.LOKI_PASSWORD}"
                zap:
                  scan_types: all
            """
          }
        }
      }
    }
    stage("Get configuration") {
      steps {
        cleanWs()
        git(
          url: env.GIT_CONFIG_URL,
          branch: env.GIT_CONFIG_BRANCH,
          credentialsId: env.GIT_USER_ID,
          changelog: false,
          poll: false
        )
      }
    }
    stage("DAST in Carrier container") {
      environment {
        // Carrier container internal variables
        debug="true" // Enable carrier debug outputs
        PYTHONUNBUFFERED="1" // Disable python output buffering
        config_path="${env.WORKSPACE}/${env.CARRIER_CONFIG_FILE_NAME}"
        false_positive_path="${env.WORKSPACE}/${env.CARRIER_FP_CONFIG}"
        report_name="${env.CARRIER_REPORT_NAME}"
      }
      steps {
        withCredentials(bindings: [
            usernamePassword(credentialsId: env.EMAIL_USER_ID, passwordVariable: "EMAIL_PASSWORD", usernameVariable: "EMAIL_LOGIN")
        ]) {
          script {
            carrier = docker.image(env.CARRIER_DOCKER_IMAGE)
            carrier.pull()
            carrier.inside("--entrypoint='' -u 0:0") {
              sh "run -s ${env.CARRIER_SCAN_NAME}"
              sh "mkdir -p ${env.WORKSPACE}/reports"
              sh "cp -f /tmp/reports/* ${env.WORKSPACE}/reports/"
            }
            if (isUnix()) {
              sh "docker image prune -f"
            }
          }
        }
      }
    }
    stage("Get DAST results") {
      steps {
        script {
          if (fileExists("reports/${env.CARRIER_REPORT_NAME}.xml")) {
            junit "reports/${env.CARRIER_REPORT_NAME}.xml"
          }
          if (fileExists("reports/${env.CARRIER_REPORT_NAME}.html")) {
            archiveArtifacts artifacts: "reports/${env.CARRIER_REPORT_NAME}.html"
          }
        }
      }
    }
    stage("Clean-up") {
      steps {
        cleanWs()
      }
    }
  }
}
```
