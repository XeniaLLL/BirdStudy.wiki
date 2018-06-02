hashmap:https://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html
很有意思的是hashset是由hashmap实现的，所以，我想通过前者学习再深入了解后者，
这个前辈写了实现的过程：http://zhangshixi.iteye.com/blog/673143
加载因子：如果哈希表中的元素放得太满，就必须进行rehashing(再哈希)。再哈希使哈希表元数增倍，并将原有的对象重新导入新的哈希表元中，而原始的哈希表元被删除。load factor(加载因子)决定何时要对哈希表进行再哈希。在Java编程语言中，加载因子默认值为0.75，默认哈希表元为101。（真对不起老师）
