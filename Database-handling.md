mysql: /usr/local/mysql

cd /usr/local/mysql
# export database:
## toivo's computer
bin/mysqldump -uadam -p walltwisters > path-to-dump-file    (e.g. /Users/toivo/NetBeansProjects/adams/draft/wally.sql
(password: rocky)
## adam's computer
bin/mysqldump -uroot -p WT_Test > /Users/adam/NetBeansProjects/PhpProject1/wally.sql

# import database
## toivo's
bin/mysql -uadam -p walltwisters < path-to-dump-file
## adam's
bin/mysql -uroot -p WT_Test < path-to-dump-file

