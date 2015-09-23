1. Installare PostgreSQL + PostGIS
2. Creare nuovo db 'BDGT'
3. Installare estensioni plpythonu, postgis, postgis_topology sul db
4. Creare utenti 'bdgt' e 'audb'
5. Ripristinare dump db
6. Scaricare ExtJS SDK 4.2.1 e installare Sencha CMD
7. Scaricare e installare Netbeans
8. Clonare repository GitHub
9. Copiare sdk di openlayers 2.13.1 e geoext 2.0.2 in Web Pages
   * geoext2 è configurato in webapp/.sencha/app/sencha.cfg
10. Settare la password db in src/test/resources/jdbc.properties
11. Clean&build da Netbeans
12. Copiare postgresql-9xxxx.jar da target/lib alla cartella glassfish/domains/domain1/lib del glassfish locale (se non è già presente)
13. In Netbeans andare su services, avviare GlassFish e aprire Domain Admin Console
14. Creare un JDBC Pool (AUDBPool, DataSource) e relativa JDBC Resource jdbc/audb
    * Il nome della risorsa jdbc/audb è configurato in persistence.xml