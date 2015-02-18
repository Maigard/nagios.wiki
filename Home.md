For the nagios configuration model, we have looked at the [nagios sourceforce object documentation](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html) and moved all configuration items into objects. All objects will be stored within the `Nagios.instance` object during the life time of the chef-converge. Templates will iterate over all the objects within the `Nagios.instance` and populate the configuration. The configuration item objects can be controlled/created by executing chef_providers or by creating the objects manually by targeting the create method. 

* [[commands.cfg]]
* [[contacts.cfg]]
* [[hostgroups.cfg]]
* [[hosts.cfg]]
* [[resource.cfg]]
* [[servicedependencies.cfg]]
* [[servicegroups.cfg]]
* [[services.cfg]]
* [[templates.cfg]]
* [[timeperiods.cfg]]

The default configuration is loaded via the recipe `recipes/_load_default_config.rb`  
You can skip loading this configuration by setting the attribute:  
`default['nagios']['server']['load_default_config'] = false`  
  
| Attribute                                           | Default  |
|:----------------------------------------------------|:---------|
|`default['nagios']['server']['load_default_config']` | `true`   |