## JOM reference
### Create Entity Manager
    Usage:
    Properties props=new Properties();
    props.put("cql.contactpoints", "localhost");
    props.put("cql.keyspace","jom_test");
    props.put("cql.synctableschema", "true");
    props.put("cql.packagestoscan", "org.w3cloud.jom.testmodels");
    CqlEntityManager em=CqlEntityManagerFactory.createEntityManger(props);