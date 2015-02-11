This file contains the nagios configuration for all services. To create services, you can use the `nagios_service` provider within your recipes.  
Example:
```
nagios_service 'default-service' do
  options 'service_description'    => 'default-service',
          'name'                   => 'default-service',
          'active_checks_enabled'  => 1,
          'passive_checks_enabled' => 1,
          'parallelize_check'      => 1,
          'obsess_over_service'    => 1,
          'check_freshness'        => 0,
          'notifications_enabled'  => 1,
          'event_handler_enabled'  => 1,
          etc....
end
```

To create services as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Service.create('default-service')
obj.name = 'default-service'
obj.active_checks_enabled = 1
obj.passive_checks_enabled = 1
obj.parallelize_check = 1
obj.obsess_over_service = 1
obj.check_freshness = 0
obj.notifications_enabled = 1
obj.event_handler_enabled = 1
etc....
```
  
Configurable items are:
```
command_name <provider name>  
command_line	
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#service)