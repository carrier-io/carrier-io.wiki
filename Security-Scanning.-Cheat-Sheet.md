```console
$ docker run --rm -it getcarrier/dast:1.0 run --help
usage: dusty [-h] [-c CONFIG] [--fp-config FP_CONFIG]
             [--config-data CONFIG_DATA] -s SUITE [-d]

Security Scanning Orchestration

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Scan config file path [/tmp/scan-config.yaml]
  --fp-config FP_CONFIG
                        False positive config file path [/tmp/scan-
                        config.yaml]
  --config-data CONFIG_DATA
                        Config data provided as a string. This option will
                        overwrite the config file if specified
  -s SUITE, --suite SUITE
                        Suite from the config file to execute
  -d, --debug           Debug mode
```
