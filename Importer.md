* Crete an instance of MariaDB
* Save your credentials in ./soweego/importer/resources/db_credentials.json; following this structure:

```[json]
{
    "DB_ENGINE" : "mysql+pymysql",
    "HOST" : "localhost",
    "USER" : "root",
    "PASSWORD" : "dba",
    "TEST_DB" : "soweego",
    "PROD_DB" : "soweego"
}
```

* Creates a model class which extends BaseEntity:

```[python]
from sqlalchemy import Column
from sqlalchemy import ForeignKey
from sqlalchemy import String
from sqlalchemy import Integer

from .base_entity import BaseEntity

class BibsysEntity(BaseEntity):
    __tablename__ = "bibsys"

    id = Column(Integer, ForeignKey('base_entity.id'), primary_key=True, autoincrement=True)
    alias_name = Column(String)
    # ....
```

* Create you handler method/procedure for dump "scraping"

```[python]
from soweego.importer.services.db_manager import DBManager

def handle(file_path: str, mappings: dict, orm_model: BibsysEntity):
    db_manager = DBManager('db_credential_path')
    session = db_manager.new_session()
    # ...
```

* Add to your DB session your model instances 

```[python]
current_entity = orm_model(...)
session.add(current_entity)
```

* Import into the DB the session changes

```[python]
session.commit()
```
* pass your handler as argument in the ImportService.refresh_dump() method