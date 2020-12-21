This page contains code snippets and the created outcome, mainly based on the test cases available.

* [Prerequisites](#prereq)
* [Need to knows](#basic)
    * [My first class](#class1)
    * [My second class - the one with Javadocs](#class2)
* [Extended examples](#extended)
* [Rare use cases](#rare)

<a name="prereq"><a>
## Prerequisites

1. The most relevant object is `JCodeModel` - it contains all the data structures files etc for a single generation run. So `final JCodeModel cm = new JCodeModel ();` is always a good starting point.
2. Afterwards you can create classes, interfaces and enumerations but you can also add resource files (like XML or SQL files) as part of your generated code. The example code snippet (see below for more) `cm._package ("org.example")._class ("MyFirstClass");` would create the directory structure `org/example` and create a file `MyFirstClass.java` in that new directory.
3. Once all of the code is generated, you need to serialize it to disk. The relevant class to do this is `JCMWriter`. It takes an instance of `JCodeModel` as a constructor argument, lets you customize the output a bit and via the `build` method the results are written to a directory on disk (via the `File`-based methods) or onto a generic `Writer` of your choice. Different base directory for Java-classes and resources can be provided to accomodate e.g. the requirements of the Maven folder structure.

<a name="basic"><a>
## Need to knows

<a name="class1"><a>
### My first class

Create a class with one field and one getter and one setter
```java
    final JCodeModel cm = new JCodeModel ();
    final JDefinedClass jClass = cm._package ("org.example")._class ("MyFirstClass");
    final JFieldVar jField = jClass.field (JMod.PRIVATE, String.class, "text");

    // getter
    final JMethod jGet = jClass.method (JMod.PUBLIC, String.class, "getText");
    jGet.body ()._return (jField);

    // setter
    final JMethod jSet = jClass.method (JMod.PUBLIC, cm.VOID, "setText");
    final JVar jParam = jSet.param (String.class, "text");
    jSet.body ().assign (JExpr._this ().ref (jField), jParam);
```

Created Java code:

```java
package org.example;

public class MyFirstClass {
    private String text;

    public String getText() {
        return text;
    }

    public void setText(String text) {
        this.text = text;
    }
}
```

<a name="class2"></a>
### My second class - the one with Javadocs

The second class enhances the first class with two constructor - one that has no argument and one that has a constructor parameter. Additionally Javadoc comments are created to make the code more explaining.

*Note:* for the rest of the examples no Javadocs are emitted for the sake of improved readability

```java
    final JCodeModel cm = new JCodeModel ();
    final JDefinedClass jClass = cm._package ("org.example")._class ("MySecondClass");
    jClass.javadoc ().add ("This is my second class comment");
    jClass.javadoc ().addAuthor ().add ("JCodeModel authors");

    final JFieldVar jField = jClass.field (JMod.PRIVATE, String.class, "text");

    // Empty constructor
    JMethod jCtor = jClass.constructor (JMod.PUBLIC);
    jCtor.javadoc ().add ("This is a no-argument constructor");

    // Constructor with Parameter
    jCtor = jClass.constructor (JMod.PUBLIC);
    JVar jParam = jCtor.param (String.class, "text");
    jCtor.body ().assign (JExpr._this ().ref (jField), jParam);
    jCtor.javadoc ().add ("This is the constructor with a parameter");
    jCtor.javadoc ().addParam (jParam).add ("The new text to be set");

    // getter
    final JMethod jGet = jClass.method (JMod.PUBLIC, String.class, "getText");
    jGet.body ()._return (jField);
    jGet.javadoc ().add ("This is a getter");
    jGet.javadoc ().addReturn ().add ("The text value");

    // setter
    final JMethod jSet = jClass.method (JMod.PUBLIC, cm.VOID, "setText");
    jParam = jSet.param (String.class, "text");
    jSet.body ().assign (JExpr._this ().ref (jField), jParam);
    jSet.javadoc ().add ("This is a setter");
    jSet.javadoc ().addParam (jParam).add ("The new text to be set");
```

Created Java code:

```java
package org.example;


/**
 * This is my second class comment
 * 
 * @author JCodeModel authors
 */
public class MySecondClass {
    private String text;

    /**
     * This is a no-argument constructor
     */
    public MySecondClass() {
    }

    /**
     * This is the constructor with a parameter
     * 
     * @param text
     *     The new text to be set
     */
    public MySecondClass(String text) {
        this.text = text;
    }

    /**
     * This is a getter
     * 
     * @return
     *     The text value
     */
    public String getText() {
        return text;
    }

    /**
     * This is a setter
     * 
     * @param text
     *     The new text to be set
     */
    public void setText(String text) {
        this.text = text;
    }
}
```

<a name="extended"><a>
## Extended examples

TODO

<a name="rare"><a>
## Rare use cases

TODO