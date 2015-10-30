In one of the newer, larger commits (236dfa9f8ed5da3c624b2d0dc4d93f4cfa10552f) we changed a sizable chunk of the LRS codebase. This page is here to help those who want to update their code and want to keep all existing data in their database. Please use this, as well as the official South [pages](http://south.readthedocs.org/en/latest/tutorial/part1.html).

_**NOTE:** Before you perform any of these steps first remove any activity objects in the DB that have an empty authorization (if you have HTTP auth turned on.)_

1. Stop the LRS and install the south application
2. Run `python manage.py syncdb` to install the south tables
3. Run `python manage.py convert_to_south lrs` to convert the lrs app
4. Run `python manage.py migrate` to perform the actual initial migration
5. Pull the new code (make sure to add the authoritative field back into the Activity model after pulling in the code. We'll remove it later -> Fix any conflicts -> commit code
6. Run `pip install -r requirements.txt` to install any new python libraries
7. Run `python manage.py schemamigration oauth_provider --initial` to initialize the oauth_provider app with south

8. Look in the oauth_provider app for a migrations folder. You should see the initial script for it named 0001_initial.py. Replace the forwards and backwards methods with this snippet:
```python
    def forwards(self, orm):
        db.rename_table('lrs_nonce', 'oauth_provider_nonce')
        db.rename_table('lrs_consumer', 'oauth_provider_consumer')
        db.rename_table('lrs_token', 'oauth_provider_token')

        if not db.dry_run:
            orm['contenttypes.contenttype'].objects.filter(app_label='lrs', model='consumer').update(app_label='oauth_provider')
            orm['contenttypes.contenttype'].objects.filter(app_label='lrs', model='token').update(app_label='oauth_provider')
            orm['contenttypes.contenttype'].objects.filter(app_label='lrs', model='nonce').update(app_label='oauth_provider')

        db.send_create_signal('oauth_provider', ['nonce'])
        db.send_create_signal('oauth_provider', ['token'])
        db.send_create_signal('oauth_provider', ['consumer'])


    def backwards(self, orm):
        pass

```
9. Run `python manage.py migrate lrs` to run the script with our new changes
10. Run `python manage.py migrate oauth_provider` just to make sure that script runs
11. Create a dummy field in a model in oauth_provider models.py so we can generate a new script
12. Run `python manage.py schemamigration oauth_provider --auto` to generate the script
13. Look in the oauth_provider app for the migrations folder once again. You should see the dummy script starting with 0002. Replace the forwards and backwards methods with this snippet (test in the Nonce table was my dummy field):

```python
    def forwards(self, orm):
        # Adding field 'Nonce.test'
        db.add_column('oauth_provider_nonce', 'test',
                      self.gf('django.db.models.fields.BooleanField')(default=False),
                      keep_default=False)

        db.add_column('oauth_provider_consumer', 'rsa_signature', self.gf('django.db.models.fields.BooleanField')(default=False), keep_default=False)
        db.add_column('oauth_provider_consumer', 'xauth_allowed', self.gf('django.db.models.fields.BooleanField')("Allow xAuth", default=False), keep_default=False)
        db.delete_column('oauth_provider_consumer', 'default_scopes')

        db.add_column('oauth_provider_nonce', 'timestampe', self.gf('django.db.models.fields.PositiveIntegerField')(db_index=True), keep_default=False)

        db.delete_column('oauth_provider_token', 'lrs_auth_id')

        db.alter_column('oauth_provider_consumer', 'secret', models.CharField(max_length=2048))
        db.alter_column('oauth_provider_consumer', 'key', models.CharField(max_length=256))
        db.alter_column('oauth_provider_token', 'secret', models.CharField(max_length=2048))
        db.alter_column('oauth_provider_token', 'key', models.CharField(max_length=32))


    def backwards(self, orm):
        # Deleting field 'Nonce.test'
        db.delete_column('oauth_provider_nonce', 'test')
```

14. Run `python manage.py migrate oauth_provider`
15. Remove the dummy field from models.py
16. Run `python manage.py schemamigration oauth_provider --auto`
17. Run `python manage.py migrate oauth_provider` to remove the field
18. Remove the authoritative field in the Activity model in the lrs models.py file
19. Run `python manage.py schemamigration lrs --auto`
20. Run `python manage.py migrate lrs`
21. Add `SOUTH_TESTS_MIGRATE = False` in settings.py
22. Turn LRS back on