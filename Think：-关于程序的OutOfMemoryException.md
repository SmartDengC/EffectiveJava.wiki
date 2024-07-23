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


程序容易出现OOM的情况：
1 本地缓存，如果本地缓存没有及时处理，缓存的占有会也来越大造成OOM
2 监听器和回调，如果你实现了一个API，客户端注册了回调，但是没有显示的注销，除非你采取一些措施，否则这些回调对象就会不断的积累。