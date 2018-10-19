The project holds two setups: the test one and the production one.
The next steps are common for both the environments:
1. [Setup Docker in your machine](https://www.docker.com/get-started)
1. Move to the **root of the project** and **don't move** unless it's written further in this document.
1. Open the file `.env` with a text editor.
1. Edit `DUMP_FOLDER=` with the path in which you want to store the downloaded dumps.

## Testing environment
1. Run the bash script `./scripts/docker/run_soweego_test.sh`
1. Now you have an bash to work using *soweego*
1. To run soweego: `python3 -m soweego`

You'll have also a MariaDB instance running.
## Production environment
1. Run the bash script `./scripts/docker/run_soweego_prod.sh`
1. To override the credentials of the database, give to the script above a `.json` file formatted like `${PROJECT_ROOT}/soweego/importer/resources/db_credentials.json`

Both the setups include a shared folder with the host: `/app/dump`.
It is provided to store the dumps and preserve them through multiple executions.