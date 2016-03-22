## JOM reference
### Create Entity Manager
Store EntityManager as a static variable at the application level. For each, keyspace create an entity manager.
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
   public class App{
     private static CqlEntityManager em;
     public static void init(){
       Properties props=new Properties();
       //cql.contactpoints: if you have multiple nodes, specify their ip addresses separated by comma.
       // example: 111.222.222.1,111.222.222.2,111.222.222.3"
       props.put("cql.contactpoints", "localhost");
       props.put("cql.keyspace","jom_test");

       //cql.synctableschema: If true, the table schema will be auto created, otherwise schema will be untouched.
       // Any new fields added will be synced. But, it can not delete columns.
       props.put("cql.synctableschema", "true");

       //cql.packagestoscan Specify all your packages that contain your entity objects.
       //Annotate your domain objects with @CqlEntity annotation.
       props.put("cql.packagestoscan", "org.w3cloud.jom.testmodels");
       
       //Following properties are only required if you clusters communicate using SSL.
       props.put("cql.ssl", "true");
       props.put("cql.ssl.truststorePath", "/full/path/.truststore"); //Truststore file name with full path
       props.put("cql.ssl.truststorePassword", "password");
       props.put("cql.ssl.keystorePath", "/full/path/.keystore");
       props.put("cql.ssl.keystorePassword", "yourpassword");
    
        em=CqlEntityManagerFactory.createEntityManger(props);
      }
    }
</pre>
 
### Entity Object Annotations
####@CqlEntity
Annotate, you domain object classes with @CqlEntity annotation.