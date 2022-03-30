# 网址&工具

JDK API 1.8中文版：[点击下载](https://github.com/lskyo/Java/blob/master/JDK%20API%201.8%E4%B8%AD%E6%96%87%E7%89%88.CHM)

# 集合

**Collection(abstract )**

- List(abstract，子接口)
  - ArrayList
  -  LinkedList
  - Vector
    - Stack
- Set(abstract，子接口)
  - HashSet
    - LinkedHashSet
  - TreeSet(sorted)
- Queue

**Map(abstract，接口)**

- HashMap
  - LinkedHashMap
- WeakHashMap
- IdentityHashMap
- HashTable
- TreeMap(sorted)

# IO流

**字节流**

```java
BufferedInputStream bis = new BufferedInputStream(new FileInputStream("foo.in"));
```

- InputStream(abstract class)
  - FileInputStream——用于读取诸如图像数据的原始字节流
  - BufferedInputStream
- OutputStream(abstract class)
  - FileInputStream——用于写入诸如图像数据的原始字节流
  - BufferedOutputStream

**字符流**

```java
  BufferedReader in = new BufferedReader(new FileReader("foo.in")); 
```

- Reader(abstract class)
  - InputStreamReader——它读取字节，并使用指定的charset将其解码为字符
    - FileReader——阅读字符文件的便利类,无法指定charset
  - BufferedReader
  - StringReader
- Writer(abstract class)
  - OutputStreamWriter
    - FileWriter
  - BufferedWriter
  - StringWriter

