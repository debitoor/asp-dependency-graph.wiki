neo4j can be downloaded from http://neo4j.com/download/. The free community edition is sufficient.

After downloading it, alter the configuration to work with the code out of the box:

1. Open `<neo4j folder>/conf/neo4j-server.properties` in a plain text editor.
2. Ensure that the `org.neo4j.server.webserver.port` var is set to `7474`.
3. Set the `dbms.security.auth_enabled` var to `false`. This disables authentication and allows anonymous access. For our purpose, this is OK, and way easier to set up.
4. Set `org.neo4j.server.webserver.address` to `0.0.0.0`. This enables clients from other machines to access the database. Again, this is purely a convenience.
