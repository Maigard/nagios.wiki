This file contains the nagios configuration for all commands. To create commands, you can use the `nagios_command` provider within your recipes.  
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
  
Configurable items are:
```
command_name	check_pop  
command_line	/usr/local/nagios/libexec/check_pop -H $HOSTADDRESS$	
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#command)