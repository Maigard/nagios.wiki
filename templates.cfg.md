This file contains the nagios configuration for all templates. To create templates, you must specify the `name` attribute on the objects within the nagios providers. When doing this, the `register` option will be enforced to `0` so for nagios the object will only be handled as a template.  
Example:

```javascript
define someobjecttype {
  object-specific variables ...
  name		template_name
  use		name_of_template_to_use
  register	[0/1]
}
```

Example for host template:  

```ruby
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

[More information about object inheritance can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)