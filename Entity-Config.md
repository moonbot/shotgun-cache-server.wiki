Entity Config files defines all the settings on a per entity basis for how data is stored in the local caching layer.  They are just json dictionaries saved to a file.

This includes:
- Which fields to store
- Shotgun filters to further limit whats cached

and Elasticsearch settings such as:
- index name
- doc_type
- dynamic_templates
- mappings per field

## How they're created
The easiest way to create the entity configs is by using the create-entity-configs tool
```
$ shotgunCache create-entity-configs Asset Shot
```

This will automatically create the json files containing your entity configs.
By default, this includes all the available fields from Shotgun for each entity.

## Customizing Cached Fields
You can limit which fields are cached by removing unnecessary fields from the generated entity config files.  
Just open the json file in a text editor and delete the dictionary entries under the `fields` key for fields you don't want to cache.

## Customizing Shotgun Filters
By default, the cache is setup to ignore entities that are in archived projects.
You can remove this filter, or add additional filters by editing the `filters` key in the entity config.
For reference on these filters, check out [Shotgun's Filter Reference](https://github.com/shotgunsoftware/python-api/wiki/Reference%3A-Filter-Syntax)
