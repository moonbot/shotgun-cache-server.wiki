Validating the cache can be performed in two ways
- Count Validation
- Data Validation

NOTE: Any EventLogEntry's recorded during data/count retrieval is factored into the validation.  
This fixes the potential loopholes created by the limitation of not being able to load data from a snapshotted point in time.


## Count Validation
This is the quickest form of validation, and the most lightweight.  
It simply retrieves the current entity counts that should be cached from shotgun and compares it to the counts of what's actually stored in the cache db.

Because this is a lightweight and fast check, by default all entity types will be validated in this mode.

```
$ shotgunCache validate-counts
```

You can supply specific entity types to check separated by spaces

```
$ shotgunCache validate-counts Asset Shot
```

## Data Validation
This is a much heavier process, and can take a lot longer.  
This will retrieve data for a list of fields from both Shotgun and the cache and ensure the data matches.  
This also reports any missing entities per entity ID.  
Where `validate-counts` only compares the total entity counts, `validate-data` will make sure the ID's actually match as well.

```
$ shotgunCache validateData
```

You can supply specific entity types to check separated by spaces

```
$ shotgunCache validate-data Asset Shot
```

You can also supply different filters or limits.
WARNING: It is advised that you avoid doing complete data validation over large amounts of entities because it causes a heavy load on Shotgun's servers.
Instead restrict your validation to a smaller subset of entities.

```
$ shotgunCache validate-data --filters [['id','greater_than', 1000], ['id','less_than', 4000]] --order [{'field_name':'created_at','direction':'asc'}] --fields ['id','type'] --limit 1000 --page 2
```