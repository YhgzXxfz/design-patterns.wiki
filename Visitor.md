**POLYMOPHISM & SINGLE DISPATCH**
```Java
interface Element {
    void doIt();
}

class E1 implements Element {

    @Override
    public void doIt() {
        System.out.println("I'm E1");
    }
}

class E2 implements Element {

    @Override
    public void doIt() {
        System.out.printf("I'm E2");
    }
}
```
It's nice but when we need to add more actions to element, more methods need to be added in the *Element* interface.
<br><br>

**SEMI-DOUBLE DISPATCH**
```Java
interface Element {
    void doIt(Operation o);
}

interface Operation {

    void perform();
}

class E1 implements Element {

    @Override
    public void doIt(Operation o) {
        o.perform();
    }
}

class E2 implements Element {

    @Override
    public void doIt(Operation o) {
        o.perform();
    }
}
```
Delegate the actions to a suitable interface, and each time when the actions evolute, only the implementation of *Operation* changes, while the structure of *Element* remains the same. <br>
**Semi** means the *Operation* does the same action to every element.
<br><br>

**DOUBLE DISPATCH**
```Java
interface Element {
    void doIt(Operation o);
}

interface Operation {

    void doWhenE1();
    void doWhenE2();
}

class E1 implements Element {

    @Override
    public void doIt(Operation o) {
        o.doWhenE1();
    }
}

class E2 implements Element {

    @Override
    public void doIt(Operation o) {
        o.doWhenE2();
    }
}
```
*Operation* has a proper action for each element, so the action performed at run-time depends on the instance of *Element* and that of *Operation*, meaning **double dispatch**
<br><br>

**DOULBE DISPATCH**
```Java
interface Element {
    void doIt(Operation o);
}

interface Operation {

    void doWhenE1(Element e);
    void doWhenE2(Element e);
}

class E1 implements Element {

    @Override
    public void doIt(Operation o) {
        o.doWhenE1(this);
    }
}

class E2 implements Element {

    @Override
    public void doIt(Operation o) {
        o.doWhenE2(this);
    }
}
```
Same as the above, with *Operation* taking a reference of *Element*