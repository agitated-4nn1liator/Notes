- It is a structural design pattern, meaning it deals with object composition.
- It uses a placeholder object to control access to another object.
- Instead of interacting directly with the main object, the client talks to the proxy, which then manages the interaction.
- This is useful for things like controlling access, delaying object creation until it's needed (lazy initialization), logging, or adding security checks.

> Before sending the request to the real object, the proxy can take care of additional tasks like caching, security, logging, and lazy loading.
# Proxy Chaining
Chaining proxies in the Proxy Design Pattern means connecting them in a sequence, where each proxy adds its behavior or checks before passing the request to the next proxy or the real object. 
# Components Of Proxy Design Pattern
## Subject (Real Object Interface)
- It is the common interface or an abstract class shared by the `RealSubject` and `Proxy`.
- It declares methods that the `Proxy` uses to control access to the `RealSubject`.
- It usually includes the methods that client can invoke on the `RealSubject` via the `Proxy`.
## Real Subject (Real Object)
- It is the actual object that the `Proxy` represents and controls access to.
- It contains the real implementation of the business logic and the resources that the client wants to access.
- It implements the operations declared by the `Subject` interface.
## Proxy
- It acts as the placeholder for the `RealSubject` and controls access to the real object.
- It may also provide additional functionality such as lazy loading, access control, or logging.
- It implements the same interface as the `RealSubject` (`Subject`).
- It also maintains a reference to the `RealSubject`.
# Implementing Proxy Design Pattern
Steps to implement a simple Proxy Design Pattern:
1. **Create the Real Object interface:** Define an interface or abstract class that represents the operations the real object will provide. Both the real object and proxy will implement this interface.
2. **Create the Real Object:** This class implements the interface and contains the actual logic or operation that the client wants to use.
3. **Create the Proxy class:** The Proxy class also implements the Real Object interface. It holds a reference to the real object and controls access to it. The proxy can add extra logic like logging, caching, or security checks before calling the real object's methods.
4. **Client uses the Proxy:** Instead of creating the real object directly, the client interacts with the proxy. The proxy decides when and how to forward the client’s request to the real object.
## Example Implementation Of Proxy Design Pattern
**Common interface shared by the Real Object and the Proxy:**
```java
interface Image {
  void display();
}
```

**Real Object implementing the Image interface:**
```java
public class RealImage implements Image {
  private String fileName;

  RealImage(String fileName) {
    this.fileName = fileName;
    loadImageFromDisk();
  }

  private void loadImageFromDisk() {
    System.out.println("Loading image from disk: " + fileName);
  }

  public void display() {
    System.out.println("Displying image: " + fileName);
  }
}
```

**Proxy class that also implements the Image interface:**
```java
public class ProxyImage implements Image {
  private RealImage realImage;
  private String fileName;

  ProxyImage(String fileName) {
    this.fileName = fileName;
  }

  public void display() {
    if(realImage == null) {
      realImage = new RealImage(fileName);
    }
    realImage.display();
  }
}
```

**Client implementation of the Proxy Design Pattern:**
```java
public class ClientImplementation {
  public static void main(String[] args) {
    String fileName = "demo.jpg";

    Image image = new ProxyImage(fileName);

    image.display();

    image.display();
  }
}
```
The output of the above code will be:
```shell
Loading image from disk: demo.jpg
Displying image: demo.jpg
Displying image: demo.jpg
```
**Explanation:**
- The image will be loaded only once using the `ProxyImage` object enabling lazy loading.
# Need For Proxy Design Pattern
## Lazy Loading
- In scenarios where creating or initializing an object is resource intensive, the Proxy delays the creation of objects until they are actually needed.
- It improves performance by avoiding unnecessary resource allocation.
## Access Control
- Proxies are used to enforce access control policies.
- By acting as a gatekeeper to the real object, proxies can restrict access based on certain conditions, providing security or permission checks.
## Protection Proxy
- Protection proxies control access to a real object by adding an additional layer of security checks.
- They can ensure that the client code has the necessary permissions before allowing access to the real object.
## Caching
- Proxies can implement caching mechanisms to store results or resources.
- This is particularly useful when repeated operations on a real object can be optimized by caching previous results, avoiding redundant computations or data fetching.
## Logging And Monitoring
- Proxies provide a convenient point to add logging or monitoring functionalities.
- By intercepting method calls to the real object, proxies can log information, track usage, or measure performance without modifying the real object.
# When To Use
- **Lazy Loading:** When you need to postpone the creation of a resource-intensive object until it is actually required.
- **Access Control:** To control and manage access to an object, ensuring specific conditions or permissions are met before allowing client interaction.
- **Resource Optimization:** To optimize resource utilization, such as by caching results or previously fetched data, thereby improving performance.
- **Distributed Systems:** When interacting with objects located at different addresses or systems, as the proxy can handle communication details.
# When Not To Use
- **Overhead for simple operations:** Avoid using Proxies for simple implementation or objects that are not resource-intensive as it may introduce unnecessary complexity.
- **Unnecessary Abstraction:** If your application does not require lazy loading, access control, or other functionalities provided by proxies, introducing them can lead to needless abstraction and code complexity.
- **Negative performance impact:** Avoid Proxies if adding a proxy negatively impacts performance instead of improving it, especially for lightweight objects where creation overhead is minimal.
- **No access control requirements:** When there are no access control needs, and the client can directly interact with the real object without restrictions.
- **Eager loading is acceptable:** If eager loading of objects is permissible and does not affect system performance, a proxy for lazy loading might be unnecessary.
