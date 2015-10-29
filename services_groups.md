### Service Groups
  
Create a nagios\_servicegroups data bag that will contain definitions for service groups. Each service group will be named based on the id of the data bag.  
  
```javascript
{
  "id": "ops",
  "alias": "Ops",
  "notes": "Services for ops"
}
```
  
You can group your services by using the "servicegroups" keyword in your services data bags. For example, to have your ssh checks show up under the ops service group, you could define it like this:  
  
```javascript
{
  "id": "ssh",
  "hostgroup_name": "all",
  "command_line": "$USER1$/check_ssh $HOSTADDRESS$",
  "servicegroups": "ops"
}
```
