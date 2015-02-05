This file contains the nagios configuration for all servicegroups. To create servicegroups, you can use the `nagios_servicegroup` provider within your recipes.  
Example:
```
nagios_servicegroup 'default-servicegroup' do
  options 'alias'   => 'Service group name',
          'members' => 'service1, service2',
          'notes'   => 'Some information about the services',
end
```

To create servicegroups as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Servicegroup.create('default-servicegroup')
obj.alias = 'Service group name'

```

[More information about hosts can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#servicegroup)