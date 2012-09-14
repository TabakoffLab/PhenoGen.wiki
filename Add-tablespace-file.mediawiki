====How to add a datafile for a tablespace====
Log in to the database as sysdba.
Find out what data files already exist using the following query in sql:
<pre>
select file_name from dba_data_files;
</pre>
Then modify the following statement in SQL to add another data file.
<pre>
alter tablespace INIA add datafile '/data/Ora11g/app/oracle/oradata/dev/INIA24.dbf' size 4G
</pre>

[[Oracle Administration|Go back to Oracle Administration]]