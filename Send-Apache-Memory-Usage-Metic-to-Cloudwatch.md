Obtain the memory utilization of all apache processes in MB

`mem=$(ps -C httpd -O rss | gawk '{ count ++; sum +=  }; END {count --; print sum/1024 ;};')`

Obtain the instance id from instance metadata

`instance_id=$(curl -s -w '\n' http://169.254.169.254/latest/meta-data/instance-id)`

Send metric to cloudwatch using AWS CLI command `aws cloudwatch put-metric-data` 

`aws cloudwatch put-metric-data --namespace HttpServerMetrics --metric-name HttpServerMemUtilization --dimension InstanceId=$instance_id --value $mem --unit "Megabytes"`



