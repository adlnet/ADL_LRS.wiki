Migrations are a way of changing your database schema from one version into another (i.e adding/dropping models, adding/editing/deleting fields, etc). Django is limited in this regard because it only handles adding/dropping models in your schema, but what happens when you just want to edit a field? It can get tiresome to continuously drop/add your database after every little field change. South gives you the tools to easily get around this. For more information visit [south](http://south.aeracode.org/).

Here's a quick example of using south with the LRS (It is installed with the setup script and already added as an installed app in the settings file):

1. Run `python manage.py syncdb` The first time it is ran it loads the South table in the database.
1. After it is added, run `python manage.py convert_to_south lrs` to create your migration schema.
1. Make your change to the field(s) in models.py
1. Then run `python manage.py schemamigration lrs --auto` to apply your changes to the migration. 
1. Afterwards simply run `python manage.py migrate lrs` to apply the changes.
1. May have to run `python manage.py syncdb --migrate`