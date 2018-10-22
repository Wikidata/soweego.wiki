1. Ensure to have the [testing environment](https://github.com/Wikidata/soweego/wiki/How-do-I-test-soweego-on-my-machine%3F) setup

1. Create a model for the database you want to add in `${PROJECT_ROOT}/soweego/commons/models/`

1. Call it `${NEW_DATABASE}_entity.py` and paste the snippet below. It is enough to replace `${NEW_DATABASE}` with your database name.

```[python]
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""${NEW_DATABASE} orm model"""

__author__ = ''
__email__ = ''
__version__ = '1.0'
__license__ = 'GPL-3.0'
__copyright__ = 'Copyleft 2018, '

from sqlalchemy import Column, ForeignKey
from sqlalchemy import String
from sqlalchemy.engine import Engine

from .base_entity import BaseEntity
from .base_link_entity import BaseLinkEntity

from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class ${NEW_DATABASE}Entity(BaseEntity, Base):
    __tablename__ = "${NEW_DATABASE}"
    # TODO define missing non-standard fields

class ${NEW_DATABASE}LinkEntity(BaseLinkEntity, Base):
    __tablename__ = "musicbrainz_link"
    catalog_id = Column(String(32), ForeignKey(${NEW_DATABASE}Entity.catalog_id), 
                        index=True)

```

1. **TODO** explain `dump_state.py`

1. create the file `${PROJECT_ROOT}/soweego/importer/${NEW_DATABASE}/handler.py`

1. create the file `${PROJECT_ROOT}/soweego/importer/${NEW_DATABASE}/__init__.py`

1. Below the skeleton of your `handler.py`

```[python]
#!/usr/bin/env python3
# coding: utf-8

"""TODO docstring"""


import sqlalchemy
from soweego.commons.db_manager import DBManager
from soweego.commons.file_utils import get_path
from soweego.commons.models.${NEW DATABASE}_entity import ${NEW DATABASE}Entity

def handler(tar_dump_path):
    # Open the connection with the database and recreates the database table
    db_manager = DBManager(
        get_path('soweego.importer.resources', 'db_credentials.json'))
    db_manager.drop(${NEW DATABASE}Entity)
    db_manager.create(${NEW DATABASE}Entity)

    # Extract data from the dump to fill every field of ${NEW DATABASE}Entity
    # For each person you extract
    session = db_manager.new_session()
    # stuff ...
    session.add(entity_describing_person_I_have_just_extracted)
    # stuff...
    session.commit()
```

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