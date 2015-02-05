# Configuration
For the nagios configuration model, we have looked at the [nagios sourceforce object documentation](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html). All objects will be stored within the `Nagios.instance` object during the life time of the chef-converge. The templates can be controlled by executing providers or creating the objects manually. 

* [[commands.cfg]]
* contacts.cfg
* hostgroups.cfg
* hosts.cfg 
* resource.cfg (wip)
* servicedependencies.cfg
* servicegroups.cfg
* services.cfg
* templates.cfg
* timeperiods.cfg