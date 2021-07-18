# Introduction

Execution of distributed loads can be done using [Control-Tower](https://hub.docker.com/r/getcarrier/control_tower) and [Interceptor](https://hub.docker.com/r/getcarrier/interceptor) combination.

All distributes execution organised using [Arbiter - Distributed Task Queue](https://github.com/carrier-io/arbiter) with [Rabbit](https://www.rabbitmq.com/getstarted.html) as a broker

Control-Tower is a central module responsible for execution passing command to distributed executors (Interceptors), Other words control-tower is command-line interface running in docker container.

Interceptors are managers placed on worker type of services. Interceptor is plane worker configured to run configurable amount of tasks per server (e.g. more power server has, more tasks it can handle in parallel).

**Note:** *Control-Tower require Interceptors running to function properly, as it checks for available workers before sending a task for execution.*

# Control-Tower

_Executor for distributing jobs. Suppose to be used in CI jobs_

### Configuration

You can run distributed tests using the control tower container and docker run command:

```
docker run -t --rm -e galloper_url=${galloper_url} -e project_id=${project_id} -e token=${auth_token} \
            getcarrier/control_tower:2.5 --test_id=${test_id}
```

`galloper_url` - your Galloper URL (you can find it in project secrets)

`project_id` - your project ID (you can find it in project secrets)

`auth_token` - Auth token generated for your project (you can generate and save it in project secrets)

`test_id` - uuid for your test in test planner (you can find it on Backend test planner page)

### Optional execution parameters

All these parameters by default configured in a test planner. But you can override them:

`-c` - Name of container to run the job e.g. getcarrier/dusty:latest 

`-e` - Execution params for jobs e.g. 
```
       {
         'host': 'localhost',
         'port': '443', 
         'protocol': 'https'
         'project_name': 'MY_PET',
         'environment':'stag',
         'test_type': 'basic'
       }
```
`-t` - Type of a job: e.g. free-style, perfmeter, perfgun. 

`-n` - Name of a job (e.g. unique job ID, like %JOBNAME%_%JOBID%)

`-q` - Number of parallel workers to run the job

`-r` - Rabbit (interceptor) queue name to run the job. Used to pass different tasks to different interceptors to address Geo distributed scenarios

### Example:
```
docker run -t --rm -e galloper_url=${galloper_url} -e project_id=${project_id} -e token=${auth_token} \
            getcarrier/control_tower:2.5 --test_id=${test_id} -e '{"cmd": "-Jfoo=bar"}'
```

There is an ability to execute different tests in different geo locations or with different scenarios simply repeating the parameters
 
### Distributed Example:

```
docker run -t --rm -e galloper_url=${galloper_url} -e project_id=${project_id} -e token=${auth_token} \
            getcarrier/control_tower:2.5 --test_id=${test_id} -e '{"cmd": "-Jfoo=bar"}' \
            -r us_west -q 1 \
            -r us_east -q 1 
```

# Interceptor

Task manager based on arbiter worker

Should be installed on any machine or VM that planned to be used as a jobs executor

### Execution

```
docker run -d --rm -v /var/run/docker.sock:/var/run/docker.sock  \
      -e RAM_QUOTA=4g -e CPU_QUOTA=2 -e CPU_CORES=2 -e RABBIT_HOST=$RABBIT_HOST -e RABBIT_USER=$RABBIT_USER \
      -e RABBIT_PASSWORD=$RABBIT_PASSWORD -e VHOST=$PROJECT_VHOST -e QUEUE_NAME=$QUEUE_NAME \
      -e LOKI_HOST=http://$LOKI_HOST
      getcarrier/interceptor:2.5
```

Interceptor need docker.sock to be mounted as it going to provision new containers on host os

`CPU_CORES` - workers count

`RAM_QUOTA` - ram quota per worker

`CPU_QUOTA` - cpu quota per worker

`RABBIT_HOST` - address of your rabbit service (just a name or IP, w/o port and protocol)
 
`VHOST` - virtual host for Rabbit in your project (you can find it in project secrets)

`RABBIT_USER` - is a username to your Rabbit server. (you can find it in project secrets)

`REDIS_PASSWORD` - is a password to your Rabbit server. (you can find it in project secrets)

`QUEUE_NAME` - Rabbit (interceptor) queue name to run the workers.

`LOKI_HOST` - address of your Loki service (just a name or IP, w/o port and protocol). Using for streaming logs.


