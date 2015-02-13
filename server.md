All Nagios server attributes are located under: `node['nagios']['server']`

| attribute                       | type                 |
|:--------------------------------|:---------------------|
| `log_file`                      | \<file_name>         |
| `cfg_file`                      | \<file_name>         |
| `cfg_dir`                       | \<directory_name>    |
| `object_cache_file`             | \<file_name>         |
| `precached_object_file`         | \<file_name>         |
| `resource_file`                 | \<file_name>         |
| `temp_file`                     | \<file_name>         |
| `temp_path`                     | \<directory_name>    |
| `status_file`                   | \<file_name>         |
| `status_update_interval`        | \<seconds>           |
| `nagios_user`                   | \<username / gid>    |
| `nagios_group`                  | \<groupname / uid>   |
| `enable_notifications`          | \<0/1>               |
| `execute_service_checks`        | \<0/1>               |
| `accept_passive_service_checks` | \<0/1>               |
