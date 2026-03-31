# PostgreSQL DB

Colab stores its main data in a postgres relational database.

## locally
### install
Install a postgres container (colab_postgres) in docker with 
* a database for your data (colab) with its user (colab)
* a database for the automated tests (colab_test) with its user (colab_test)

following the [colab install procedure](https://github.com/Heigvd/colab/?tab=readme-ov-file#postgresql).

### access
Run the command `docker exec -it colab_postgres psql -U colab`

or `docker exec -it colab_postgres psql -U colab_test`

Now you can execute SQL or PSQL commands.

## dev + prod
### install
Done through the helm chart.

### access
Run the command `kubectl exec -it -n colab <pod-name-like-colab-psql-xxx> -- psql -U colab`

## liquibase
Liquibase is used to update the database structure. See [[the liquibase wiki page|Liquibase]].

## cheat sheet + tips
### PSQL commands

If you add a `+` after the `\d[.]`, you will have extra information.

`\d` : list of tables + sequences 

`\d <a-table-name>` : detail of the table : columns, indexes, foreign keys

`\dt` : list of tables

`\ds` : list of sequences

`\di` : list of indexes

`\l` : list of databases

`\dn` : list of schemas

`\du` : list of database roles

`\db` : list of tablespaces

`\q` or `exit` : quit

### SQL

A command always ends with a `;`

`select version();` : to get the version of PostgreSQL

#### count team members
`select * 
from teammember 
join (select count(*) as cnt, user_id, project_id from teammember where user_id is not null and project_id is not null 
group by user_id, project_id) cntdoubles 
on teammember.user_id = cntdoubles.user_id and teammember.project_id = cntdoubles.project_id 
where cnt >1;`

`select * from teammember order by project_id, user_id;`

`select count(*) as cnt, user_id, project_id from teammember group by user_id, project_id;`

#### subcards on same position
`select parent_id, x, y , count(*) as cnt from card where parent_id is not null group by parent_id, x, y having count(*) > 2;`

## references
* https://www.postgresql.org/
* https://www.postgresql.org/docs/14/index.html