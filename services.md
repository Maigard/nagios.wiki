### Services
To add service checks to Nagios create a `nagios_services` data bag containing definitions for services to be monitored. This allows you to add monitoring rules without directly editing the services and commands templates in the cookbook. Each service will be named based on the id of the data bag item and the command will be named using the same id prepended with "check\_". Just make sure the id in your data bag doesn't conflict with a service or command already defined in the templates.  
  
Here's an example of a service check for sshd that you could apply to all hostgroups:  
  
```javascript
{
  "id": "ssh",
  "hostgroup_name": "linux",
  "command_line": "$USER1$/check_ssh $HOSTADDRESS$"
}
```
  
You may optionally define the service template for your service by including `service_template` and a valid template name.  
  
Example:
```javascript
"service_template": "special_service_template".
```  

You may also optionally add a service description that will be displayed in the Nagios UI using "description": "My Service Name". If this is not present the databag item ID will be used as the description. You use defined escalations for the service with 'use\_escalation'. See ___Service_Escalations__ for more information.  
  
You may also use an already defined command definition by omitting the command\_line parameter and using use\_existing\_command parameter instead:  
  
```javascript
{
  "id": "pingme",
  "hostgroup_name": "all",
  "use_existing_command": "check-host-alive"
}
```
  
You may also specify that a check only be run if the nagios server is in a specific environments. This is useful if you have nagios servers in several environments but you would like a service check to only apply in one particular environments. Use the <tt>activate_check_in_environment</tt> as an Array and specify the different environments like here below:  
  
```javascript
{
  "id": "ssh",
  "hostgroup_name": "linux",
  "activate_check_in_environment": [ "staging", "production" ],
  "command_line": "$USER1$/check_ssh $HOSTADDRESS$"
}
```
