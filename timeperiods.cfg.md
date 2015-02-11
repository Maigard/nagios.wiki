This file contains the nagios configuration for all time periods. To create time periods, you can use the `nagios_timeperiod` provider within your recipes.  
Example:
```
nagios_timeperiod '24x7' do
  options 'alias' => '24 Hours A Day, 7 Days A Week',
          'times' => { 'sunday'    => '00:00-24:00',
                       'monday'    => '00:00-24:00',
                       'tuesday'   => '00:00-24:00',
                       'wednesday' => '00:00-24:00',
                       'thursday'  => '00:00-24:00',
                       'friday'    => '00:00-24:00',
                       'saturday'  => '00:00-24:00'
                     }
end
```

To create time periods as objects, you call the create method on the class. The problem here is that you cannot add period items by name, you will need to convert them also into objects and push them into the object.  
Example:
```ruby
obj = Nagios::Timeperiod.create('24x7')
obj.alias = '24 Hours A Day, 7 Days A Week'
item = Nagios::Timeperiodentry.new('monday', '00:00-24:00')
obj.push(item)

or

obj.push(Nagios::Timeperiodentry.new('sunday', '00:00-24:00'))
```
  
Configurable items are:
```
timeperiod_name	<provider name>
alias
[weekday]	timeranges
[exception]	timeranges
exclude
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#timeperiod)