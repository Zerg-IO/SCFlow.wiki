**download image**
docker pull liquibase/liquibase

**clone the repository**

**go to the path**
SCFlow\db\
**create an empty sqlite db **with the name SCFlow.db

**open cli and execute**
docker run --rm -v /.../SCFlow/db:/liquibase/db -v /.../SCFlow/db/changeLogs:/liquibase/changelog -v /.../SCFlow/db/liquibase.docker.properties:/liquibase/liquibase.docker.properties liquibase/liquibase --defaultsFile=/liquibase/liquibase.docker.properties update