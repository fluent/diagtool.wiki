# Overview  
The diagtool collects files and parameters and compresses output as tar.gz format. The sample output file is provided in followed link:  
https://github.com/fluent/diagtool/blob/dev/sample/output/diagout-20200508232122.tar.gz  
The directory tree would be:
```
# tree
.
|-- diagtool.output
|-- etc
|   |-- sysctl.conf
|   `-- td-agent
|       `-- td-agent.conf.mask
|-- netstat_n.output.mask
|-- ntp_info.output
|-- os_env.output
|-- td-agent_env.output
|-- ulimit_n.output
`-- var
    `-- log
        |-- messages.mask
        `-- td-agent
            |-- buffer
            |   `-- td
            |-- td-agent.log-20200424.gz.mask
            |-- td-agent.log-20200425.gz.mask
            |-- td-agent.log-20200426.gz.mask
            |-- td-agent.log-20200427.gz.mask
            |-- td-agent.log-20200507.gz.mask
            |-- td-agent.log-20200508.mask
            `-- td-agent.log.mask
```
## Diagtool Log
#### diagtool.output
The diagtool.output contains the output of diagtool. There are information like what files and directories are collected, the results of validation and which files are masked by diagtool.
## Output required to confirm mandatory requirements
#### ntp_info.output
The ntp_info.output has the command output of 'chronyc sources' to check if the NTP is set and the connection is correctly established. The NTP is one of the mandatory requirements described in before installation steps.  
https://docs.fluentd.org/installation/before-install
#### ulimit_n.output
The ulimit_n.output holds the command output of 'ulimit -n'. The maximum number of file descriptor is also mandatory requirements described in before installation steps and the output should be larger than '65535'. The parameters are validated within the diagtool and the validation results are stated in command output and 'diagtool.output'.  
https://docs.fluentd.org/installation/before-install
#### etc/sysctl.conf
The etc/sysctl.conf contains the information regarding network kernel parameters. The required parameters are also described in before installation steps. The parameters are validated as well as ulimit and the validation results are stated in command output and 'diagtool.output'.  
https://docs.fluentd.org/installation/before-install

## OS parameters and enviroments
#### os_env.output
The netstat_n.output has the command output of 'hostnamectl' which contains the OS and kernel version. 
#### netstat_n.output
The netstat_n.output has the command output of 'netstat -n'. The output is used to confirm the network connectivity between td-agent forwarder and aggregator. By default, the mask function is applied to the netstat_n.output in order to sanitize the hostname(FQDN) and IP addresses. 

## TD-Agent 
#### td-agent_env.output
The netstat_n.output has the command output of 'systemctl cat td-agent' which contains the path of log and config files. Since the path of log and config files may differ from default, the diagtool also uses td-agent_env.output to automatically specify the path.

#### etc/td-agent/td-agent.conf


 
