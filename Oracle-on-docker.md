**oracleinanutshell/oracle-xe-11g - Docker Image | Docker Hub**

**Setup Oracle trên docker **

docker pull oracleinanutshell/oracle-xe-11g

docker run -d -p 49161:1521 -e ORACLE_ALLOW_REMOTE=true oracleinanutshell/oracle-xe-11g

create user itgadmin identified by itgadmin;

CREATE USER itgadmin IDENTIFIED BY apassword;

GRANT CONNECT TO itgadmin;

GRANT EXECUTE on itgadmin.procedure TO itgadmin;

Provide roles
GRANT CONNECT,RESOURCE,DBA TO itgadmin;
--Provide privileges
GRANT CREATE SESSION, GRANT ANY PRIVILEGE TO itgadmin;
GRANT UNLIMITED TABLESPACE TO itgadmin;

GRANT CREATE ANY table, ALTER ANY table, DROP ANY table, SELECT ANY table TO itgadmin;

GRANT CREATE ANY SEQUENCE, ALTER ANY SEQUENCE, DROP ANY SEQUENCE, SELECT ANY SEQUENCE TO itgadmin;

Grant create any view, drop any view to itgadmin;

ALTER USER itgadmin ENABLE EDITIONS;


