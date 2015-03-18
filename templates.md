### Templates  

Templates are optional, but allow you to specify combinations of attributes to apply to a service. Create a `nagios_templates` data bag that will contain definitions for templates to be used. Each template need only specify id and whichever parameters you want to override.  
  
Here's an example of a template that reduces the check frequency to once per day and changes the retry interval to 1 hour.  
  
```javascript
{
  "id": "dailychecks",
  "check_interval": "86400",
  "retry_interval": "3600"
}
```
  
You then use the template in your service data bag as follows:  
  
```javascript
{
  "id": "expensive_service_check",
  "hostgroup_name": "linux",
  "command_line": "$USER1$/check_example $HOSTADDRESS$",
  "service_template": "dailychecks"
}
```
