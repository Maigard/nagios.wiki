This file contains the nagios configuration for all templates. To create templates, you must specify the name attribute on the objects within the nagios providers.  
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

```
nagios_host 'default_host' do
  options 'name' => 'default_host'
end
```

[More information about object inheritance can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)