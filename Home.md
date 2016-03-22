## JOM reference
### Create Entity Manager
* Store EntityManager as a static variable at the application level.
* Have a separate entity manager for each, keyspace.
* You can connect to SSL enabled nodes.
* Each property of createEntityManager is documented below.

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
Annotate your domain objects with @CqlEntity annotation. JOM will create schema, if it does not exist. If the schema  exists, it compares and adds the missing columns. 
<pre>
@CqlEntity
public class CarModel {
....
}
</pre>

####@CqlId
* Partition key field is annotated with CqlId(idType=IdType.PARTITION_KEY) annotation.
* Cluster key field is annotated with CqlId(idType=IdType.CLUSTER_KEY) annotation.
* More than one field can be annotated with this annotation to make a composite key.

####@CqlAutoGen
* Any UUID field can be annotated with @CqlAutoGen
* JOM auto populates such ID fields with a GUID value.

####@CqlTransient
* Any in-memory variables that you do not want to persist in the database, mark it with @CqlTransit annotation.

####@CqlEmbed
*  Do not annotate embedded (eg. Address) object with @CqlEntity.
*  JOM create fields for each embedded object.
*  Field naming convention: deliver_address__city.
 <pre>
  @CqlEntity
  public class Customer{
  .....
    @CqlEmbed
    public Address deliveryAddress;
  ...
  }
</pre>

####@CqlStoreAsJson
* List or array of String can be stored as json
<pre>
   @CqlStoreAsJson
   public List\<String\> phoneNos;
</pre>
* @CqlStoreAsJson does not work well with list of Objects like List of Addresses.
* For such situations, use String addressListJson to store json and Serialize and Load manually.
<pre>
	@JsonIgnore
	public String addressesJson;
	@CqlTransient
	public List\<Address\> addresses;
</pre>

### Supported Java Datatypes
* int, long, boolean, String.
* java.util.Date
* UUID
* java.math.BigDecimal
### CqlEntityManager Interface
CqlEntityManager is the core interface that your DAO will be using to perform the CRUD operations.
`public interface CqlEntityManager {`
	`<T> T findOne(CqlStatement<T> statement);`
	`<T> List<T> findAll(CqlStatement<T> statement);`
	`<T> long count(CqlStatement<T> statement);`
	`<T> List<T> findAll(CqlStatement<T> statement, CqlFilter<T> filter);`
	`<T> Object[] findAllOneColumn(String coloumnNameToBeSelected, CqlStatement<T> statement);`
	`<T> void findAllOneColumn(Set<Object>objSet, String coloumnNameToBeSelected, CqlStatement<T> statement);`

	`/**`
	 `* Inserts an entity into the cassandra column family`
	 `* @param entity`
	 `*/`
	`void insert(Object entity);`
	`/**`
	 `* Updates an entity into the cassandra column family `
	 `* @param entity`
	 `*/`
	`void update(Object entity);`
	`/**`
	 `* Updates one or few columns specified by the statemnt.set`
	 `* @param entity`
	 `* @param statement`
	 `*/`
	`<T >void updateColumn(T entity, CqlStatement<T> statement);`

	`void delete(Object entity);`
	`<T>void deleteByKey(Class<T>entityClass, Object...keys);`
	
	`//A conscious decision was made not write wrapper around datastax BatchStatement`
	`/**`
	 `* Insert with support for light weight transaction. Don't  forget to call execute at the end.  `
	 `* @param batchStatement A conscious decision was made not write wrapper around datastax BatchStatement`
	 `* @param entity`
	 `*/`
	`void insert(BatchStatement batchStatement, Object entity);`
	`/**`
	 `* Update with support for light weight transaction. Don't  forget to call execute at the end.`
	 `* @param batchStatement A conscious decision was made not write wrapper around datastax BatchStatement`
	 `* @param entity`
	 `*/`
	`void update(BatchStatement batchStatement, Object entity);`
	
	`/**`
	 `* updateColumn with support for light weight transaction. Don't  forget to call execute at the end.`
	 `* @param batchStatement A conscious decision was made not write wrapper around datastax BatchStatement`
	 `* @param entity`
	 `* @param statement`
	 `*/`
	`<T >void updateColumn(BatchStatement batchStatement, T entity, CqlStatement<T> statement);`

	`/**`
	 `* delete with support for light weight transaction. Don't  forget to call execute at the end. `
	 `* @param batchStatement A conscious decision was made not write wrapper around datastax BatchStatement`
	 `* @param entity`
	 `*/`
	`void delete(BatchStatement batchStatement, Object entity);`
	`/**`
	 `* deleteByKey with support for light weight transaction. Don't  forget to call execute at the end. `
	 `* @param batchStatement A conscious decision was made not write wrapper around datastax BatchStatement`
	 `* @param entityClass`
	 `* @param keys`
	 `*/`
	`<T>void deleteByKey(BatchStatement batchStatement, Class<T>entityClass, Object...keys);`
	`/**`
	 `* Executes the statements added by prior update calls made by passing a BatchStatement Parameter`
	 `* @param batchStatement`
	 `*/`
	`void execute(BatchStatement batchStatement);`
	
`}`

