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