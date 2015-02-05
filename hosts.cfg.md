This file contains the nagios configuration for all hosts. To create hosts, you can use the `nagios_host` provider within your recipes.  
Example:
```
nagios_host 'default-host' do
  options 'name'                         => 'default-host',
          'notifications_enabled'        => 1,
          'event_handler_enabled'        => 1,
          'flap_detection_enabled'       => nagios_boolean(nagios_attr(:default_host)[:flap_detection]),
          'process_perf_data'            => nagios_boolean(nagios_attr(:default_host)[:process_perf_data]),
          'retain_status_information'    => 1,
          'retain_nonstatus_information' => 1,
          'notification_period'          => '24x7',
          'register'                     => 0,
          'action_url'                   => nagios_attr(:default_host)[:action_url]
end
```

To create hosts as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Host.create('default-host')
obj.name = 'default-host'
obj.notifications_enabled = 1
obj.event_handler_enabled = 1
obj.flap_detection_enabled = nagios_boolean(nagios_attr(:default_host)[:flap_detection])
etc...
```

[More information about hosts can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#host)