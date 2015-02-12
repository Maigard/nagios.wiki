This file contains the nagios configuration for all $USERx$ variables. To create these variables, you can use the `nagios_resource` provider within your recipes. $USERx$ macros are useful for storing sensitive information such as usernames, passwords, etc. They are also handy for specifying the path to plugins and event handlers - if you decide to move the plugins or event handlers to a different directory in the future, you can just update one or two $USERx$ macros, instead of modifying a lot of command definitions.  
  
Nagios supports up to 256 $USERx$ macros ($USER1$ through $USER256$)
  
Resource files may also be used to store configuration directives for external data sources like MySQL, etc.  
  
Example:
```
nagios_resource 'USER1' do
  options 'value' => node['nagios']['plugin_path']
end
```

To create resources as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Resource.create('USER1')
obj.value = node['nagios']['plugin_path']
```
  
Configurable items are:
```
key <provider name>  
value	
```
   
[More information about USER macro's can be found here]
(http://nagios.sourceforge.net/docs/3_0/macrolist.html#user)