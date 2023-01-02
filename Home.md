Welcome to the Monitoring_infrastructure wiki!
[system managaer](https://labs.vocareum.com/web/2167980/1168454.0/ASNLIB/public/docs/lang/en-us/images/install-agent.png)

{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "log_group_name": "HttpAccessLog",
            "file_path": "/var/log/httpd/access_log",
            "log_stream_name": "{instance_id}",
            "timestamp_format": "%b %d %H:%M:%S"
          },
          {
            "log_group_name": "HttpErrorLog",
            "file_path": "/var/log/httpd/error_log",
            "log_stream_name": "{instance_id}",
            "timestamp_format": "%b %d %H:%M:%S"
          }
        ]
      }
    }
  },
  "metrics": {
    "metrics_collected": {
      "cpu": {
        "measurement": [
          "cpu_usage_idle",
          "cpu_usage_iowait",
          "cpu_usage_user",
          "cpu_usage_system"
        ],
        "metrics_collection_interval": 10,
        "totalcpu": false
      },
      "disk": {
        "measurement": [
          "used_percent",
          "inodes_free"
        ],
        "metrics_collection_interval": 10,
        "resources": [
          "*"
        ]
      },
      "diskio": {
        "measurement": [
          "io_time"
        ],
        "metrics_collection_interval": 10,
        "resources": [
          "*"
        ]
      },
      "mem": {
        "measurement": [
          "mem_used_percent"
        ],
        "metrics_collection_interval": 10
      },
      "swap": {
        "measurement": [
          "swap_used_percent"
        ],
        "metrics_collection_interval": 10
      }
    }
  }
}
Logs: Two web server log files to be collected and sent to CloudWatch Logs
Metrics: CPU, disk, and memory metrics to sent to CloudWatch Metrics

[ Monitoring application logs using CloudWatch Logs](https://labs.vocareum.com/web/2167980/1168454.0/ASNLIB/public/docs/lang/en-us/images/cloudwatch-logs.png)

for 404 while trying to login in the given ec2 ip address

then we get alarm whenever the ec2 gets stopped from cloud watch sns
![https://drive.google.com/file/d/1qNiP4RXjozclZLuWd3rmNjRD5cGXlj4c/view?usp=drivesdk](ec2 instances stops)
