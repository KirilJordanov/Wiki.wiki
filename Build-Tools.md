###Required Reading  
  [Ant Basics](http://ant.apache.org/manual/index.html)  
  [Maven Basics](http://maven.apache.org/)  
  [The Maven 2 tutorial](http://docs.codehaus.org/display/MAVENUSER/The+Maven+2+tutorial)  
  [Gradle](https://www.gradle.org/)  
  [Jenkins](http://jenkins-ci.org/)  

###Задачи  
1. Да се напише ANT скрипт за компилиране и пакетиране на съществуващ проект.  
Проектът трябва да има следната структура:  
 * MyProject
 * src/com/clouway/MyClass.java
 * test/com/clouway/MyClassTest.java
 * lib/log4j.jar
 * build.xml

  Проектът трябва да се компилира в jar файл, като за главен клас (main class) трябва да се     постави класа MyClass. След пакетиране на проекта, изходния файл трябва да се намира в target/ директория, която трябва да е на същото ниво, както src и testдиректориите.  

  Имената на тасковете трябва да са следните:  
  * package - пакетира приложението
  * compile - компилира приложението

  След изпълнението на задачата, приложението трябва да може да бъде стартирано със следната команда от конзолата:  

  java -jar MyProject.jar  

  **Допълнителни условия:**
 * Класа MyClass да използва класове от log4j библиотеката, например класа Logger.  

2. Да се генерира проект с maven.  
Проекта трябва да има следната структура:  
 * myproject (jar)  
 * myproject-bl (jar) (Business layer)  
 * myproject-pl (jar)( Persistence layer )  
 * myproject-bo (jar) (Business objects)  

 **Допълнителни условия:**  

 * Всеки един от проектите трябва да е зависим от junit и log4j  
 * Проекта myproject-pl трябва да зависи от jdbc драйвера на mysql  
 * Проекта трябва да може да се пакетира с mvn package  
 * Проекта трябва да може да се компилира с mvn compile  

 Трябва да се изпробват възможнистите за пакетирането до самостоятелен jar, като за целта може да използвате [jar jar maven plugin'a](http://sonatype.github.io/jarjar-maven-plugin/)  

  **!!! Да се направи съпоставка между двата инструмента (maven и ant) и да се определят какви са предимствата и недостатъците на всеки от тях.**