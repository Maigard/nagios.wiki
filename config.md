The databag information is loaded via the recipe `recipes/_load_databag_config.rb`  
You can skip loading this configuration by setting the attribute:  
`node['nagios']['server']['load_databag_config'] = false`  
  
| Attribute | Default |
|:----------|:--------|
|`node['nagios']['server']['load_databag_config']` | `true`   |

  
Databag-names can be changed by setting the following attributes:  
  
| Attribute | Default | Wiki |
|:----------|:--------|:-----|
|`node['nagios']['server']['load_databag_config']` | `true`   | 
|`node['nagios']['users_databag']`                 | `'users'`| [[users]] |
|`node['nagios']['services_databag']`              | `'nagios_services'`| [[services]] |
|`node['nagios']['servicegroups_databag']`         | `'nagios_servicegroups'`| [[services_groups ]] |
|`node['nagios']['templates_databag']`             | `'nagios_templates'`|  [[templates]] |
|`node['nagios']['hosttemplates_databag']`         | `'nagios_hosttemplates'`| [[host_templates]] |
|`node['nagios']['eventhandlers_databag']`         | `'nagios_eventhandlers'`| [[event_handlers]] |
|`node['nagios']['unmanagedhosts_databag']`        | `'nagios_unmanagedhosts'`| [[unmanagedhosts]] |
|`node['nagios']['serviceescalations_databag']`    | `'nagios_serviceescalations'`| [[service_escalations]] |
|`node['nagios']['hostgroups_databag']`            | `'nagios_hostgroups'`| [[host_groups]] |
|`node['nagios']['hostescalations_databag']`       | `'nagios_hostescalations'`| [[host_escalations]] |
|`node['nagios']['contacts_databag']`              | `'nagios_contacts'`| [[contacts]] |
|`node['nagios']['contactgroups_databag']`         | `'nagios_contactgroups'`| [[contacts]] |
|`node['nagios']['servicedependencies_databag']`   | `'nagios_servicedependencies'`| [[service_dependencies]] |
|`node['nagios']['timeperiods_databag']`           | `'nagios_timeperiods'`| [[time_periods]] |
|`node['nagios']['users_databag_group']`           | `'sysadmin'`|


http://nagios.sourceforge.net/docs/3_0/objectinheritance.html