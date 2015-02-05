# Configuration
For the nagios configuration model, we have looked at the [nagios sourceforce object documentation](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html).

All objects will be stored within the `Nagios.instance` object during the life time of the chef-converge.  
The templates can be controlled by executing providers or creating the objects manually. 

* commands.cfg
* contacts.cfg
* hostgroups.cfg
* hosts.cfg 
* resource.cfg (wip)
* servicedependencies.cfg
* servicegroups.cfg
* services.cfg
* templates.cfg
* timeperiods.cfg


## commands.cfg
The commands.cfg holds the configuration for all commands.  
To create commands, you can use the `nagios_command` provider within your recipes.  
Example:
```
nagios_command 'check_nrpe_alive' do
  options 'command_line' => '$USER1$/check_nrpe -H $HOSTADDRESS$ -t 20'
end
```

To create commands as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Command.create('check_nrpe_alive')
obj.command_line = '$USER1$/check_nrpe -H $HOSTADDRESS$ -t 20'
```

## contacts.cfg
The contacts.cfg holds the configuration for all contacts.  
To create contacts, you can use the `nagios_contact` provider within your recipes.  
Example:
```
nagios_contact 'root' do
  options 'alias'                         => 'Root',
          'service_notification_period'   => '24x7',
          'host_notification_period'      => '24x7',
          'service_notification_options'  => 'w,u,c,r',
          'host_notification_options'     => 'd,r',
          'service_notification_commands' => 'service_notify_by_email',
          'host_notification_commands'    => 'host_notify_by_email',
          'email'                         => 'root@localhost'
end
```

To create contacts as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Contact.create('root')
obj.alias = 'Root'
obj.service_notification_period = '24x7'
obj.host_notification_period = '24x7'
obj.service_notification_options = 'w,u,c,r'
obj.host_notification_options = 'd,r'
obj.service_notification_commands = 'service_notify_by_email'
obj.host_notification_commands = 'host_notify_by_email'
obj.email = 'root@localhost'
```

Extra note:  
Contacts that are created without any email addresses will not be created within the nagios configuration file.