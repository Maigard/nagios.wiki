This file contains the nagios configuration for all contacts. To create contacts, you can use the `nagios_contact` provider within your recipes.  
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
  
Configurable items are:
```
contact_name <provider name>
alias
use
contactgroups
host_notifications_enabled
service_notifications_enabled
host_notification_period
service_notification_period
host_notification_options
service_notification_options
host_notification_commands
service_notification_commands
email
pager
addressx
can_submit_commands
retain_status_information
retain_nonstatus_information	
```
[More information about contacts can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#contact)

By using template items, you move the object into the [[templates.cfg]] file.  
Template items are:
```
name
register
```
[More information about templates can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)