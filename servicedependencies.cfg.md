This file contains the nagios configuration for all service dependencies. To create service dependencies, you can use the `nagios_servicedependency` provider within your recipes.  
Example:
```
nagios_servicedependency 'my_service_dependency' do
  options 'host_name'                     => 'WWW1',
          'dependent_host_name'           => 'WWW1',
          'dependent_service_description' => 'Main Web Site',
          'execution_failure_criteria'    => 'n',
          'notification_failure_criteria' => 'w,u,c',
end
```

To create commands as objects, you call the create method on the class. The problem here is that you cannot add dependencies by name, but you will need to convert them also into objects and use the push or push_dependency method to add them into the object.  
  
Example:
```ruby
obj = Nagios::Servicedependency.create('my_service_dependency')

host = Nagios::Host.create('WWW1')
obj.push(host)                # host_name
obj.push_dependency(host)     # dependent_host_name

service = Nagios::Service.create('Main Web Site')
obj.push_dependency(service)  # dependent_service_description

obj.execution_failure_criteria = 'n'
obj.notification_failure_criteria = 'w,u,c'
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

By using template items, you move the object into the [[templates.cfg]] file.  
Template items are:
```
name
register
```
[More information about templates can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)