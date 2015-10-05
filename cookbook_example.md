In order to use this cookbook in the most flexible way, you may want to write a wrapper cookbook around it.
Here below some examples of what you can achieve when doing this:

As base you should create the following wrapper cookbook structure:  
metadata.rb
```ruby
# METADATA.RB
name             'nagios_wrapper'
maintainer       'Your Name'
maintainer_email 'Your Email'
license          'All rights reserved'
description      'Wrapper cookbook around Nagios'
long_description IO.read(File.join(File.dirname(__FILE__), 'README.md'))
version          '0.1.0'
depends          'nagios'
```
recipes/default.rb
```ruby
# RECIPES/DEFAULT.RB

#
# do some pre-actions here.
#

include_recipe 'nagios::default'

#
# do some post-actions here.
#
```
  
During the chef-client converge, the definitions are loaded just before the recipe compilation.  
This will mean that all definitions are available at compile-time for all recipes.  
So within your wrapper cookbook, you can define any definition and use it similar as a LWRP.  




