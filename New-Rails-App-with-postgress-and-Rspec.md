Use the following command to start a new project:

`rails new app-name -T -d postgresql`

`-T` skips adding a standard testing framework
`-d postgresql` sets the database to postgresql

`rails generate rspec:install` generates 
+ spec folder
+ rails_helper
+ spec_helper
+ .rspec file

Make these settings default by changing the .railsrc file

~/.railsrc
`
-T
-d postgresql
`