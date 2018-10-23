The project holds 2 environments: test and production.

## Get started
1. [Install Docker](https://www.docker.com/get-started);
2. `git clone https://github.com/Wikidata/soweego.git`;
2. `cd soweego`;
3. open the `.env` file with your favorite text editor;
4. edit `DUMP_FOLDER=` with the path in which you want to store the downloaded dumps.

## Test environment
1. Run `./scripts/docker/run_soweego_test.sh`;
2. now you have a BASH shell with *soweego* inside;
3. launch soweego with `python -m soweego`.

You'll have also a MariaDB instance running.

## Production environment
1. Run `./scripts/docker/run_soweego_prod.sh`;
2. to override the credentials of the database, give to the script above a `.json` file formatted like `${PROJECT_ROOT}/soweego/importer/resources/db_credentials.json`

Both the setups include a shared folder with the host: `/app/dump`.
It is provided to store the dumps and preserve them through multiple executions.