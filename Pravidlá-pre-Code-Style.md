Zakončenia riadkov (pri odosielaní na Git): **Unix (LF)**  
Dá sa to tuším aj nastaviť ako default pre git pomocou: `git config --global core.autocrlf false`  

Taby alebo medzery pre odsadzovanie: **4 medzery**.

Štýl kódu pre jazyk Java: **Štandard Java**. Príklad:  
```java
public static void main(final String[] args) throws Exception {
    final Session session = getSession();
    try {
        if (session.isOpen()) {
            System.out.println("Session is open");
        }
    } finally {
        session.close();
    }
}
```
