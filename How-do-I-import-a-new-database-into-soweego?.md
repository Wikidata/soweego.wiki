1. Ensure you have the [testing environment](https://github.com/Wikidata/soweego/wiki/How-do-I-test-soweego-on-my-machine%3F) up and running;
2. create a model file for the database you want to import in `${PROJECT_ROOT}/soweego/commons/models/`;
3. call it `${NEW_DATABASE}_entity.py` and paste the snippet below. It is enough to replace `${NEW_DATABASE}` with your database name.

```py
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""${NEW_DATABASE} ORM model"""

__author__ = '${YOUR_NAME_HERE}'
__email__ = '${YOUR_EMAIL_HERE}'
__version__ = '1.0'
__license__ = 'GPL-3.0'
__copyright__ = 'Copyleft 2018, ${YOUR_NAME_HERE}'

from sqlalchemy import Column, ForeignKey, String
from sqlalchemy.ext.declarative import declarative_base

from soweego.commons.models.base_entity import BaseEntity
from soweego.commons.models.base_link_entity import BaseLinkEntity

BASE = declarative_base()

class ${NEW_DATABASE}Entity(BaseEntity, BASE):
    __tablename__ = '${NEW_DATABASE}'
    # TODO Optional: define missing non-standard fields here

class ${NEW_DATABASE}LinkEntity(BaseLinkEntity, BASE):
    __tablename__ = '${NEW_DATABASE}_link'
    catalog_id = Column(String(32), ForeignKey(${NEW_DATABASE}Entity.catalog_id), 
                        index=True)

```

1. create the file `${PROJECT_ROOT}/soweego/importer/${NEW_DATABASE}/${NEW_DATABASE}_dump_download_helper.py`
2. create the file `${PROJECT_ROOT}/soweego/importer/${NEW_DATABASE}/__init__.py`
3. Define a class inside your `${NEW_DATABASE}_dump_download_helper.py` called `${NEW_DATABASE}DownloadHelper` that inherits from `soweego.importer.commons.models.base_dump_download_helper.BaseDumpDownloadHelper` class.
4. `BaseDownloadHelper` defines two functions to override:
    - `dump_download_uri`, which needs to compute and return the latest dump uri. You can avoid to implement this function. However you'll have to always call the import of your database with the `--download-uri` option.
    - `import_from_dump`, in which you create `${NEW_DATABASE}Entity` and `${NEW_DATABASE}LinkEntity` instances for each person and you store it in the database through the following set of instructions.

### Instructions to store entities in database
Setup:
```
db_manager = DBManager(
            get_path('soweego.importer.resources', 'db_credentials.json'))
db_manager.drop(${NEW_DATABASE}Entity)
db_manager.create(${NEW_DATABASE}Entity)
```
Creating a transaction:
```
session = db_manager.new_session()
```
Adding an entity to a transaction
```
current_entity = ${NEW_DATABASE}Entity()
...
session.add(current_entity)
```
Committing a transaction:
```
session.commit()
```

Keep your sessions as small as possibile!

## Configuration of the import command to import your database
In `importer.py` is defined the import command as follows:
```
@click.command()
@click.argument('catalog', type=click.Choice(['bne', 'discogs', 'musicbrainz']))
@click.option('--output', '-o', default='output', type=click.Path())
@click.option('--download-uri', '-du', default=None)
def import_catalog(catalog, output: str, download_uri: str) -> None:
    """Checks if there is an updated dump in the output path;
       if not downloads the dump"""

    import_service = ImportService()
    download_helper = BaseDumpDownloadHelper()

    if catalog == 'bne':
        raise NotImplementedError
    elif catalog == 'discogs':
        # TODO implement a DownloadHelper for Discogs. There's already an old style handler written
        download_helper = BaseDumpDownloadHelper()
    elif catalog == 'musicbrainz':
        download_helper = MusicbrainzDumpDownloadHelper()

    import_service.refresh_dump(
        output, download_uri, download_helper)

```
In this sequence of `if`/`elif` you have to add a case for your database. Ensure, in the case of your database, to set the `download_helper` you built previously.

The same database name you choose for the if statement needs to be added in the list: `@click.argument('catalog', type=click.Choice(['bne', 'discogs', 'musicbrainz']))`.

## Running the import process
1. Ensure to be in [test or production mode](https://github.com/Wikidata/soweego/wiki/How-do-I-test-soweego-on-my-machine%3F).
1. run `python3 -m soweego importer import_catalog ${YOUR_DATABASE_NAME}`
   
   You have the following options:
   - `--output`, `-o`, for setting the output folder in which the dump will be stored
   - `--download-uri`, `-du`, for specifying a precise dump to download