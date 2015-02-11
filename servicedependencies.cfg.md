This file contains the nagios configuration for all service dependencies. To create service dependencies, you can use the `nagios_servicedependency` provider within your recipes.  
Example:
```
nagios_servicedependency 'my_service_dependency' do
  options 'command_line' => '$USER1$/check_nrpe -H $HOSTADDRESS$ -t 20'

define servicedependency{

	host_name			WWW1

	service_description		Apache Web Server

	dependent_host_name		WWW1

	dependent_service_description	Main Web Site

	execution_failure_criteria	n

	notification_failure_criteria	w,u,c

	}

end
```

To create commands as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Command.create('check_nrpe_alive')
obj.command_line = '$USER1$/check_nrpe -H $HOSTADDRESS$ -t 20'
```
  
Configurable items are:
```
dependent_host_name
dependent_hostgroup_name
servicegroup_name
dependent_servicegroup_name
dependent_service_description
host_name
hostgroup_name
service_description <provider name>
inherits_parent
execution_failure_criteria
notification_failure_criteria
dependency_period
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#servicedependency)