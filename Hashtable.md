以下参考多位理解深入的前辈，侵权立即删除
hashmap:https://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html
很有意思的是hashset是由hashmap实现的，所以，我想通过前者学习再深入了解后者，
这个前辈写了实现的过程：http://zhangshixi.iteye.com/blog/673143
加载因子：如果哈希表中的元素放得太满，就必须进行rehashing(再哈希)。再哈希使哈希表元数增倍，并将原有的对象重新导入新的哈希表元中，而原始的哈希表元被删除。load factor(加载因子)决定何时要对哈希表进行再哈希。在Java编程语言中，加载因子默认值为0.75，默认哈希表元为101。（真对不起老师）
序列化和反序列化：https://blog.csdn.net/qq_27093465/article/details/78544505
序列化：把对象转换为字节序列的过程称为对象的序列化。
反序列化：把字节序列恢复为对象的过程称为对象的反序列化。
为了将多个对象以字节的形式保存下来（字节流才能输入文件？我初步这么认为）
// ObjectOutputStream 对象输出流，将 flyPig 对象存储到E盘的 flyPig.txt 文件中，完成对 flyPig 对象的序列化操作  
        ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(new File("d:/flyPig.txt")));  
        oos.writeObject(flyPig);  
        oos.close();//最后要关闭
反序列化： ObjectInputStream ois = new ObjectInputStream(new FileInputStream(new File("d:/flyPig.txt")));  
        FlyPig person = (FlyPig) ois.readObject(); 
transient：声明过的不会序列化
serialVersionUID 的版本号与每个可序列化类相关联，该序列号在反序列化过程中用于验证序列化对象的发送者和接收者是否为该对象加载了与序列化兼容的类
另一个讲hashmap的page,真的大佬都会深入底层研究，也许一开始速度很慢，但是之后运用java编辑效率会提升很高的！！！加油
hashtable是同步的，线程安全，但是hashmap是异步线程不安全。
终于轮到hashset:异步，但是不保证元素的顺序，不允许null；一般用它最简单


// 假设set是HashSet对象
for(Iterator iterator = set.iterator();
       iterator.hasNext(); ) { 
    iterator.next();
}   


https://www.cnblogs.com/skywang12345/p/3310835.html





