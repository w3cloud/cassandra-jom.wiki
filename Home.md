## JOM reference
### Create Entity Manager
Store EntityManager as a static variable at the application level.
<pre>
    Usage:
   public class App{
   private static CqlEntityManager em;
    public static void init(){
      Properties props=new Properties();
      props.put("cql.contactpoints", "localhost");
      props.put("cql.keyspace","jom_test");
      props.put("cql.synctableschema", "true");
      props.put("cql.packagestoscan", "org.w3cloud.jom.testmodels");
      em=CqlEntityManagerFactory.createEntityManger(props);
  }
  }
</pre>

Connecting to a ssl enabled cluster. Cassandra jom version 1.2.11 and later adds ssl support
<pre>
    Properties props=new Properties();
    props.put("cql.contactpoints", "localhost");
    props.put("cql.keyspace","jom_test");
    props.put("cql.synctableschema", "true");
    props.put("cql.packagestoscan", "org.w3cloud.jom.testmodels");
    props.put("cql.ssl", "true");
    props.put("cql.ssl.truststorePath", "/full/path/.truststore"); //Truststore file name with full path
    props.put("cql.ssl.truststorePassword", "password");
    props.put("cql.ssl.keystorePath", "/full/path/.keystore");
    props.put("cql.ssl.keystorePassword", "org.w3cloud.jom.testmodels");
    
    CqlEntityManager em=CqlEntityManagerFactory.createEntityManger(props);
</pre>
### Entity Object Annotations
####@CqlEntity