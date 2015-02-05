This file contains the nagios configuration for all servicegroups. To create servicegroups, you can use the `nagios_servicegroup` provider within your recipes.  
Example:
```
nagios_servicegroup 'default-servicegroup' do
  options 'alias'   => 'Service group name',
          'members' => 'service1, service2',
          'notes'   => 'Some information about the services',
end
```

To create servicegroups as objects, you call the create method on the class. The problem here is that you cannot add members by name, but you will need to convert them also into objects and push them into the object.   
Example:
```ruby
group = Nagios::Servicegroup.create('default-servicegroup')
group.alias = 'Service group name'

service = Nagios::Service.create('service1')
group.push(service)

or

group.push(Nagios::Service.create('service2')
```

[More information about hosts can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#servicegroup)