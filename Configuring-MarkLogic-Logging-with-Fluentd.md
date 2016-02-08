This article provides an overview of using Fluentd and MarkLogic using various logging strategies.  This does not cover all aspects of using Fluentd which can be found on the [fluentd website](http://fluentd.org)

# Prerequisites
- [Install td-agent per host](http://docs.fluentd.org/v0.12/categories/installation)
- [Install td-agent-ui](http://docs.fluentd.org/articles/fluentd-ui)
- [Install Elastic Search](https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html)
- [Install Kibana](https://www.elastic.co/guide/en/kibana/current/setup.html)

## Configuring a Elastic Search|Kibana

Fluentd comes with many options for logging results to different servers.  We will use elasticSearch plugin to store all of our logging messages and use Kibana to visualize output. For other database or endpoints please refer here:
[Output Plugin Overview](http://docs.fluentd.org/articles/output-plugin-overview)

Modify your `td-agent.conf` using the following settings:
```
## Setting Up Logging Server
<match marklogic.**>
  type elasticsearch
  host 127.0.0.1
  port 9200
  index_name marklogic_fluentd
  type_name marklogic_fluentd
  logstash_format true
  utc_index true
  include_tag_key false
</match>
```
Its important to note that for consistency we will be using the tag prefix of `marklogic.<your-resource-tag>` for all configurations.  When configuring your tag for each (in/out) plugin use this prefix to ensure logging messages get routed to proper channel.

## Capturing ErrorLog messages using rsyslog|syslog
Because MarkLogic writes errorlogs across multiple lines, the most efficient way to capture this log is to use syslog to route messages via the syslog plugin.  For our purpose we will capture the most basic configuration but additional parameters and configuration options can be found here : [syslog in plugin](http://docs.fluentd.org/articles/in_syslog)

### Configuring MarkLogic rsyslog (ubuntu)
`sudo touch /etc/rsyslog.d/marklogic.conf` add the following entry: 
```
#*.* @127.0.0.1:<port-to-log-to>
*.* @127.0.0.1:42185
```

Now restart rsyslog to have changes take affect.

```
>sudo service rsyslog restart
```
Now in your td-agent.conf add the following entry and ensure you forwarding port is the same as the one you configured for elastic search.
```
<source>
  type syslog```
*.* @127.0.0.1:42185
  port 42185
  bind 0.0.0.0
  tag marklogic.errorlog
</source>
```
In some *nix platforms the logging level is not present in syslog entries.  You can find more information for adding it [here](http://askubuntu.com/questions/79684/syslog-not-showing-log-levels-in-messages)
### Configuring MarkLogic Audit Logging

MarkLogic Audit Log routes system events based configuration through the admin console to the `AuditLog.txt` file similar to other files.  To configure which events are processed refer to MarkLogic Documentation found here [Configuring Auditing for a Group](http://docs.marklogic.com/guide/admin/auditing#id_pgfId-1057904).  

Once configured add the following to your td-agent.conf found in `/etc/td-agent/td-agent.conf`.
```
#Captures AuditLog at standard location requires Auditing to be enabled.
<source> 
  tag marklogic.auditlog
  type tail
  path /var/opt/MarkLogic/Logs/AuditLog.txt
  pos_file /var/log/td-agent/marklogic-audit-log.pos
  format /^(?<date>\d{4}\-\d{2}\-\d{2}\s\d{2}:\d{2}:\d{2}\.\d+)\s+(?:event=(?<event>[^;]*);\s+)(?:user\((?<secname>[^\)]*)\);\s*)?(?:function=(?<function>[^;]*);\s*)?(?:expr=(?<expr>[^;]*);\s*)?(?:type=(?<eventtype>[^;]*);\s*)?(?:uri=(?<uri>[^;]*);\s*)?(?:database=(?<database>[^;]*);\s*)?(?:roles=(?<role>[^;]*);\s*)?(?:success=(?<success>[^;]*);\s*)?(?:user=(?<user>[^;]*);\s*)?(?:roles=(?<roles>[^;]*);\s*)?/
  time_format %F %T.%L
</source>
```
The AuditLog is not very standardized so a Regex Pattern is required for the format to  parse the logs correctly. 

## Configuring Access Logs Logging
To configure logging for Access Logs we will be using the [tail in logger](http://docs.fluentd.org/articles/in_tail).  Each application server in MarkLogic maintains a rotating log file which is usually in the format `<app-port>_AccessLog.txt`.  The configuration for each access log is quite simple:

```
<source>
  type tail
  path /var/opt/MarkLogic/Logs/8000_AccessLog.txt
  tag marklogic.8000-accesslog
  pos_file /tmp/fluentd--1454773230.pos
  format apache2
</source>
```

## Resources
* http://docs.fluentd.org/articles/quickstart - Fluentd Getting Started
* http://fluentular.herokuapp.com/ - Test Regex Parsing
* http://docs.fluentd.org/articles/common-log-formats# - Common Logging Formats
* http://docs.fluentd.org/articles/in_tail - Properties for in_tail source parameters
* http://docs.marklogic.com/guide/admin/auditing - Documentation for Auditing
* [Configure RSysLog to Forward Fluentd](https://vexxhost.com/resources/tutorials/how-to-setup-remote-system-logging-with-rsyslog-on-ubuntu-14-04-lts/)- Forwarding Syslog