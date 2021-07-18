# Backend Test Execution

Once you have configured a test in the test planner, you can run it by clicking Play button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Run_backend_test_with_planner.png)

You can also run the test remotely using the control tower container and docker run command:

```
docker run -e galloper_url=${galloper_url} -e project_id=${project_id} -e token=${auth_token} \
            getcarrier/control_tower:2.5 --test_id=${test_id}
```

`galloper_url` - your Galloper URL (you can find it in project secrets)

`project_id` - your project ID (you can find it in project secrets)

`auth_token` - Auth token generated for your project (you can generate and save it in project secrets)

`test_id` - uuid for your test in test planner (you can find it on Backend test planner page)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Project_default_secrets.png)

Also you can find this docker run command on the Backend test planner page, just click on docker icon for particular test.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Backend_test_docker_run_command.png)

You can override the default parameters or add new parameters for the test planner using the following construction:

```
docker run -e galloper_url=${galloper_url} -e project_id=${project_id} -e token=${auth_token} \
            getcarrier/control_tower:2.5 --test_id=${test_id} -e '{"cmd": "-Jfoo=bar"}'
```

In order to stop the test you can click Cancel button on the reports page

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Backend_test_cancel_button.png)

Also, you can stop the test using Trigger post processor button on the current test report page.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Backend_test_trigger_post_processor.png)