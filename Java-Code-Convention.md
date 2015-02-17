### Making your code look nicer 

**Class Structure and Member Sort Order**

Java types should have the following member order:  
1. Nested Types (mixing inner and static classes is okay)  
2. Static Fields  
3. Static Initializers  
4. Static Methods  
5. Instance Fields  
6. Instance Initializers  
7. Constructors  
8. Instance Methods  

Members that fall into the same category (e.g. static methods) should also be sorted in this order based on visibility:  
1. public  
2. protected  
3. default   
4. private  

All methods should be sorted alphabetically. Sorting is optional but recommended for fields. For example, the following class excerpt is correctly sorted:

```java
public abstract class Foo {
  // Type declarations.
  public class FooBaz {
  }
 
  private class FooBar {
  }

  // Static field declarations.
  // Remember, fields do NOT need to be sorted.
  static String B;
  static String A;

  // Static initializer declarations.
  static {
  }

  // Static methods declarations.
  // Remember, methods do need to be sorted.
  static void aStatic() {
  }

  static void bStatic() {
  }

  // Instance field declaration.
  String bField;
  String aField;

  // Instance Initializer declarations.
  {
  }

  // Constructors declaration.
  public Foo() {
  }

  protected Foo(String s) {
  }

  Foo(int i) {
  }

  private Foo(boolean b) {
  }

  // Instance method declaration.
  public void b() {
  }

  public void c() {
  }

  protected void a() {
  }

  protected void d() {
  }

  protected void e() {
  }

  protected void f() {
  }

  String h() {
  }

  // The "abstract" keyword does not modify the position of the method.
  abstract String i();

  void j() {
  }

  private void g() {
  }
}
```


**Indentation**  
We use 2-space indents for blocks. No tabs at all, anywhere.  

We use 4-space indents after line wraps, including function calls and assignments. For example, this is correct (4 spaces after the newline):  
```java
Instrument i =
    new Instrument();
```
and this is not correct (2 spaces after the newline):  
```java
Instrument i =
  new Instrument();
```

**Line Length and Wrapping**  
Each line of text in your code should be at most 100 characters long. Use linefeed characters to break lines (Unix-style). There are some exceptions:
 * Exception: If a comment line contains an example command or a literal URL longer than 100 characters, that line may be longer than 100 characters for ease of cut and paste.
 * Exception: Import lines can go over the limit because humans rarely see them. This also simplifies tool writing.


**Acronyms in names**  
Treat acronyms and abbreviations as words. The names are much more readable:  

Good  | Bad
------------- | -------------
XmlHttpRequest  | XMLHTTPRequest
getCustomerId | getCustomerID

This style rule also applies when an acronym or abbreviation is the entire name:  

Good  | Bad
------------- | -------------
class Html  | class HTML
String url; | String URL;
long id; | long ID;

For further justifications of this style rule, see Effective Java Item 56 (Item 38 in 1st edition) and Java Puzzlers Number 68.  

**Parameterized type names**
Parameterized type names should be one capital letter. However, if readability demands longer names (particularly due to having multiple parameters), the name should be capitalized and have suffix “T”. In a nutshell, prefer &lt;T&gt; or &lt;K, V&gt;, and devolve to &lt;KeyT, ValueT&gt; if necessary.  

Good  | Bad
------------- | -------------
class Html  | class HTML
String url; | String URL;
long id; | long ID;

**Unit Testing**  
Unit tests are very important, and we strongly encourage submissions that include them, adding new unit tests for new functionality or updating existing unit tests for bug fixes.  

Tests for Java classes should be placed in a parallel source tree under test and the test class name should be suffixed with Test. For example:  
```
src/com/clouway/productname/core/EntryPoint.java
test/com/clouway/productname/core/EntryPointTest.java
```  

The use of the parallel test tree has two major advantages:  
 * You can do package scope testing (vs. a tests subpackage).
 * There is a clear separation between production and test code making packaging easier. This reduces the number of build breaks and the amount of time spent updating build files.

Test naming could be improved by adding "Goal" in front of the name of test. Lets take SellProductsTest for example. The name tells us what behaviour will be tested in this test. It gives us more information then SellServiceTest.
