## JOM reference
### Create Entity Manager
Usage:

            Properties props=new Properties();
            //You can also pass multiple contact points and port numbers.
            // Example: props.put("cql.contactpoints", "localhost:9042,anotherhost:9042");
            props.put("cql.contactpoints", "localhost");
            props.put("cql.keyspace","jom_test");
            props.put("cql.synctableschema", "true");
            //if you have more than one package to scan,
            //Pass a comma separated list
            props.put("cql.packagestoscan", "org.w3cloud.jom.testmodels");
            //Store EntityManager as a static variable at the applicaiton level.
            CqlEntityManager em=CqlEntityManagerFactory.createEntityManger(props);