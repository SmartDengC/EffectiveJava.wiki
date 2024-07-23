Welcome to the EffectiveJava wiki!

长期有效，在学习Effective Java 过程中思考的问题。
书里面提到stack的内存溢出的问题，在pop()的时候，需要将移除过后的索引设置成为null， 

```java
    public synchronized void removeElementAt(int index) {
        // ...
        elementData[elementCount] = null; /* to let gc do its work */
    }
```

所以提出了我的第一个问题，就是如果来避免代码造成的OOM？如果发生了内存溢出，如何有效的去解决？