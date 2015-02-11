This file contains the nagios configuration for all service dependencies. To create service dependencies, you can use the `nagios_servicedependency` provider within your recipes.  
Example:
```
nagios_servicedependency 'my_service_dependency' do
  options 'command_line' => '$USER1$/check_nrpe -H $HOSTADDRESS$ -t 20'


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
command_name <provider name>  
command_line	
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#servicedependency)