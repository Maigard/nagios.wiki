All Nagios server attributes are located under: `node['nagios']['server']`

| Attribute                       | Type                 |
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
| `execute_host_checks`           | \<0/1>               |
| `accept_passive_host_checks`    | \<0/1>               |
| `enable_event_handlers`         | \<0/1>               |
| `log_rotation_method`           | \<n/h/d/w/m>         |
| `log_archive_path`              | \<path>              |
| `check_external_commands`       | \<0/1>               |
| `command_check_interval`        | \<xxx>[s]            |
| `command_file`                  | \<file_name>         |
| `external_command_buffer_slots` | \<#>                 |
| `check_for_updates`             | \<0/1>               |
| `bare_update_checks`            | \<0/1>               |
| `lock_file`                     | \<file_name>         |
| `retain_state_information`      | \<0/1>               |
| `state_retention_file`          | \<file_name>         |
| `retention_update_interval`     | \<minutes>           |
| `use_retained_program_state`    | \<0/1>               |
| `use_retained_scheduling_info`  All Nagios server attributes are located under: `node['nagios']['server']`

| Attribute                       | Type                 |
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
| `execute_host_checks`           | \<0/1>               |
| `accept_passive_host_checks`    | \<0/1>               |
| `enable_event_handlers`         | \<0/1>               |
| `log_rotation_method`           | \<n/h/d/w/m>         |
| `log_archive_path`              | \<path>              |
| `check_external_commands`       | \<0/1>               |
| `command_check_interval`        | \<xxx>[s]            |
| `command_file`                  | \<file_name>         |
| `external_command_buffer_slots` | \<#>                 |
| `check_for_updates`             | \<0/1>               |
| `bare_update_checks`            | \<0/1>               |
| `lock_file`                     | \<file_name>         |
| `retain_state_information`      | \<0/1>               |
| `state_retention_file`          | <file_name>          |
| `retention_update_interval`     | <minutes>            |
| `use_retained_program_state`    | \<0/1>               |
| `use_retained_scheduling_info`  | \<0/1>               |

