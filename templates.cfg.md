Templates are being specified by supplying a name into the object. This name will become the `use` tempalte name for other objects.

```javascript
define someobjecttype {
  object-specific variables ...
  name		template_name
  use		name_of_template_to_use
  register	[0/1]
}
```

http://nagios.sourceforge.net/docs/3_0/objectinheritance.html
