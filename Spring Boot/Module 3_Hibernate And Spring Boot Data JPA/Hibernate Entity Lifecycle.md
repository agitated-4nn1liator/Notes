![[hibernate-entity-lifecycle.png]]
# Persistence Context
![[persistence-context.png]]

**Consider the following example:**
```java 
@Service  
@Data  
public class PatientService {  
    private final PatientRepository patientRepository;  
  
    public void testPatientTransaction() {  
        PatientEntity patient1 = patientRepository.findById(1L).orElseThrow();  
        PatientEntity patient2 = patientRepository.findById(1L).orElseThrow();  
  
        System.out.println(patient1 + " " + patient2);  
        System.out.println(patient1 == patient2);  
    }  
}
```
The above is a code snippet from the `PatientService` class which finds the Patient by same id and stores them in different reference variables. To run the test cases, we are using the following code in the `PatientServiceTest` class.
```java
@SpringBootTest  
public class PatientServiceTest {  
    @Autowired  
    private PatientService patientService;  
 
    @Test  
    public void testPatientTransaction() {  
        patientService.testPatientTransaction();  
    }  
}
```
Now, the above code will make 2 different database queries upon running and the output of the `pateint1 == patient2` will be `false`. This is because the database queries are not persistent and hence, not referring to the same object.

Now, To make the queries persistent and query the database only once, we can use `@Transactional` annotation:
```java
@Service  
@Data  
public class PatientService {  
    private final PatientRepository patientRepository;  

	@Transactional
    public void testPatientTransaction() {  
        PatientEntity patient1 = patientRepository.findById(1L).orElseThrow();  
        PatientEntity patient2 = patientRepository.findById(1L).orElseThrow();  
  
        System.out.println(patient1 + " " + patient2);  
        System.out.println(patient1 == patient2);  
    }  
}
```
Now, upon the running the same test case, we'll get the output `true` and the database will be queried only once.
- When we didn't use `@Transactional` both queries had their own separate persistence context.
- Using the `@Transactional` annotation makes both queries share the same persistence context.

> While in the persistence context (using `@Transactional`), we change some data, the change will be persisted to the database even if we do not make any calls to the update query. All changes will be automatically saved to the database.

