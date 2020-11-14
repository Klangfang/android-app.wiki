# Java
## Variablen

ℹ️ CamelCase


    // Leerzeile
    public long id;
    public String title;
    // Leerzeile
## Methoden, Klassen & Constructors

ℹ️ CamelCase

Parameter in eine Zeile schreiben, außer 

- die Zeile wird länger als die empfohlene Länge
- es werden mehr als 3 Parameter gesetzt

Allgemein

    zugriffsrecht Output name(Parameter) {
    //Leerzeile
    Body
    //Leerzeile
    }
    //Leerzeile

Beispiel

    public void Composition(Parameter 1,
                            Parameter 2,
                            Parameter 3) {
    //Leerzeile
    A;
    B;
    C;
    //Leerzeile
    }
    // Leerzeile



## Kommentare

**Java Documentation Comment (oder: Javadoc Comment)**


    /**
     *  <additional Info>
     **/

Used to describe **classes** and **methods:**

- What do they represent physically in the app?
- What do they do?
- What do they consist of?
- In case of methods: What do the parameters mean?

**S****ingle Line C****omments**


    // <single line comment>


**Multi-line Comment**


    /* <multi-line 
    comment> */


## General best-practices

**Link method and class names in your comments**


    {@link <method or class name>} // Methods are the same as functions in JS

Commonly used in Javadoc comments. Use this to link important relating methods or classes, when you explain what your method or class does or is built of.

ℹ️ On Mac use *cmd + click* *to jump to linked methods or classes*



----------
# Git
Once you have cloned the project, just create another branch. We use feature branches, that originate from the **develop branch**. please-name-them-like-this. They should describe what feature you are working on. 

    Example: delete-sounds-feature