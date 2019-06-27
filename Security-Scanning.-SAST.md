# Introduction
Static Application Security Testing will scan your application code.

# Quick start
Here is minimal config to scan python application and to get HTML report:
```yaml
sast: # Suite name
  # General configuration section
  test_type: "SAST"
  project_name: "My awesome project" # the name of the project used in reports
  environment: "master"   # literal name of environment (e.g. prod/stage/etc.)

  # Reporting configuration section (all report types are optional)
  html_report: true           # do you need an html report (true/false)

  # Code scanning
  language: python  # supported: python, ruby, java, nodejs, golang
```

Example docker invocation:
```bash
docker run --rm -it --name=sast \
       -v /local/path/to/scan-config.yaml:/tmp/scan-config.yaml \
       -v /local/path/to/reports:/tmp/reports \
       -v /local/path/to/code:/code \
       -e debug=true -e report_name=sast_report \
       getcarrier/sast:1.0 -s sast
```

**Note**: parameter "-s" specifies suite from configuration file.

# Supported languages and scanners
Carrier supports different code scanners - internal (built-in) and external (third-party).

Built-in languages (scanners):
* python - bandit, safety
* ruby - brakeman
* java - spotbugs, dependency_check
* nodejs - nodejsscan, npm audit, retirejs
* golang - gosec

Third-party scanners:
* Positive Technologies Application Inspector - Carrier SAST can parse PT AI report to create Jira tickets

# Configuration
SAST is configured using YAML configuration that can be provided as a file or inside environmental variable CARRIER_SCAN_CONFIG.

Configuration file contains so-called "suites". Each suite describes separate scan: only one suite is used during scanning, multiple suites can be used to specify different scan types (e.g. scan different code path or scan with different scanner selection).

Suite consists of three major sections:
1. General configuration
2. Reporting configuration
3. Scanners configuration

Configuration sections for different modules (scanners, reporting) can be included only when needed.

Configuration file can include data from environmental variables. Example: $MY_VAR will include text from "MY_VAR" variable.

In most cases scanner for code is selected automatically. Code language must be provided in ```language``` option.

**Note**: `code_path` is path to code **inside** container.

### Example

Here is an example full config:
```yaml
sast: # Suite name (name of the scan)
  # General configuration section
  test_type: "SAST"           # scan type (SAST or DAST)
  code_path: $code_path       # path to folder with code to scan. Default - /code
  project_name: $project_name # the name of the project used in reports
  environment: $environment   # literal name of environment (e.g. branch name)
  min_priority: Major         # Min priority level to process vulnerability.
                              # default - Major
                              # possible: Trivial, Minor, Major, Critical, Blocker
  language: python             # the language of application to be scanned
  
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

  ptai:
    # name of html report that to create jira tickets from
    report_name: NAME_OF_REPORT
    filtered_statuses: discarded, suspected 
                                    # separated ', '. default ['discarded', 'suspected']
    
  composition_analysis: true/false  # enable/disable composition analysis
    or
  composition_analysis:
    devdep: true/false              # for nodejs projects (optional)
      or
    files: ['requirements.txt']     # for python projects (optional)
                                    #   relative file paths to scan, 
                                    #   started from mounted code folder
```

# Running

To run Carrier SAST you need to start docker container.

Carrier SAST docker image: **[getcarrier/sast](https://hub.docker.com/r/getcarrier/sast)**

### Docker tags and versioning
* getcarrier/sast:**1.0** - Carrier SAST release version 1.0
* getcarrier/sast:**stable** - latest released version
* getcarrier/sast:**latest** - bleeding edge, not recommended for production

### Running docker container manually

Example docker invocation:
```bash
docker run --rm -it --name=sast \
       -v /local/path/to/scan-config.yaml:/tmp/scan-config.yaml \
       -v /local/path/to/reports:/tmp/reports \
       -v /local/path/to/code:/code \
       -e debug=true -e report_name=sast_report \
       getcarrier/sast:1.0 -s sast
```

Supported environmental variables:
* debug=true - enable debug outputs
* report_name=sast_report - HTML file name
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

### Creating jira tickets from PT AI html report

Please mount folder, that contains PT AI html report, to /tmp/reports docker volume.

#### scan-config.yaml example
```yaml
ptai: # Name of the scan
  jira:
    url: https://jira.com     # Url to Jira
    username: some.dude       # User to create tickets
    password: password        # password to user in Jira
    project: XYZC             # Jira project ID
    fields:
      assignee: some.dude     # Jira id of default assignee
      issue_type: Bug         # Jira issue type (Default: Bug)
      epic_link: XYZC-123     # Jira epic key (or id) 
  ptai:
    # name of html report that to create jira tickets from
    report_name: NAME_OF_REPORT
```

### Jenkins pipeline

Carrier SAST can be started inside Jenkins CI/CD pipeline.
Here is an example pipeline that will get configuration (fpconfig file) from GIT repository, scan the application code and send report via email; logs are saved in Loki.

YAML config is directly embedded into Jenkinsfile (and passed to container via environmental variable).

It is assumed that:
* GIT repository contains SAST.fpconfig file (as well as SAST.jenkinsfile)
* Jenkins credentials contain entries for GIT, email and Loki.

```groovy
pipeline {
  // Pipeline triggers. Please run at least weekly
  triggers {
    cron("@weekly")
  }
  // Pipeline parameters
  parameters {
    string(name: "BRANCH", defaultValue: "master", description: "Branch to test")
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
          env.TARGET_ENVIRONMENT = "${params.BRANCH}"
          // Credentials
          env.GIT_USER_ID = "carrier-git" // Jenkins credential ID for user with git repository access
          env.EMAIL_USER_ID = "carrier-email" // Jenkins credential ID for user with email access
          env.LOKI_USER_ID = "carrier-loki" // Jenkins credential ID for user with loki access
          // Application settings
          currentBuild.description = "Branch: ${params.BRANCH}."
          // GIT repository with configuration
          env.GIT_CODE_URL = "git@git.example.com:my-project/project-code.git" // Git repository URL, such as "git@git.example.com:org-project/org-project-carrier.git"
          env.GIT_CODE_BRANCH = "${params.BRANCH}" // Branch in repository, such as "master"
          // GIT repository with configuration
          env.GIT_CONFIG_URL = "git@git.example.com:my-project/carrier-settings.git" // Git repository URL
          env.GIT_CONFIG_BRANCH = "master" // Branch in repository
          // Email settings
          env.EMAIL_LIST = "me@example.com, notme@example.com" // List of email addresses
          env.EMAIL_USER_VARIABLE = "\$EMAIL_LOGIN" // Full login if username in credentials is without domain, otherwise use "\$EMAIL_LOGIN"
          env.EMAIL_PASS_VARIABLE = "\$EMAIL_PASSWORD" // Variable used in credentials binding
          env.EMAIL_SERVER = "smtp.office365.com" // SMTP host, such as "smtp.example.com"
          env.EMAIL_PORT = "587" // SMTP port, such as "587"
          env.EMAIL_SUBJECT = "${env.PROJECT_NAME} ${env.APPLICATION_NAME} ${env.TARGET_ENVIRONMENT} SAST scanning #${env.BUILD_NUMBER} results" // Email subject line
          env.EMAIL_BODY = "The following application was scanned: ${env.APPLICATION_NAME} (${env.TARGET_ENVIRONMENT})" // Email body text
          // Carrier settings
          env.CARRIER_MIN_PRIORITY = "Major" // Lowest priority to report, one of "Trivial", "Minor", "Medium", "Major", "Critical", "Blocker"
          env.CARRIER_SCAN_NAME = "stage_sast" // Carrier scan name, such as "preprod_dast"
          env.CARRIER_DOCKER_IMAGE = "getcarrier/sast:1.0" // Carrier docker image, such as "getcarrier/dast:1.0"
          env.CARRIER_FP_CONFIG = "SAST.fpconfig" // File with false-positive configuration, such as "ORG-PROJECT_DAST_FP.config". Should be present in repository
          env.CARRIER_REPORT_NAME = "${env.PROJECT_NAME}_SAST_${env.CARRIER_SCAN_NAME}_${env.BUILD_NUMBER}" // Report file name, such as "ORG-PROJECT_DAST_preprod_1"
          env.CARRIER_NEED_HTML_REPORT = "true" // Generate HTML report
          env.CARRIER_NEED_JUNIT_REPORT = "true" // Generate JUnit XML file
          env.CARRIER_CONFIG_FILE_NAME = ""  // Not used, see below
          withCredentials(bindings: [
            usernamePassword(credentialsId: env.LOKI_USER_ID, passwordVariable: "LOKI_PASSWORD", usernameVariable: "LOKI_LOGIN")
          ]) {
            env.CARRIER_SCAN_CONFIG = """
              # Carrier scan configuration
              ${env.CARRIER_SCAN_NAME}:
                test_type: "SAST"
                project_name: "${env.PROJECT_NAME}"
                code_path: ${env.WORKSPACE}/code
                language: python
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
            """
          }
        }
      }
    }
    stage("Get configuration and code") {
      steps {
        cleanWs()
        git(
          url: env.GIT_CONFIG_URL,
          branch: env.GIT_CONFIG_BRANCH,
          credentialsId: env.GIT_USER_ID,
          changelog: false,
          poll: false
        )
        dir("code") {
          git(
            url: env.GIT_CODE_URL,
            branch: env.GIT_CODE_BRANCH,
            credentialsId: env.GIT_USER_ID,
            changelog: false,
            poll: false
          )
        }
      }
    }
    stage("SAST in Carrier container") {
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
