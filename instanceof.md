https://blog.csdn.net/liranke/article/details/5574791
通过这个blog的介绍，我得知，instanceof 是对于引用为null 的不是相应类的实例，对于子类，其继承父类也是父类的实例，同样类继承某个接口，就还是那个接口的实例，神奇！！！
instanceof通过返回一个布尔值来指出，这个对象是否是这个特定类或者是它的子类的一个实例。
https://blog.csdn.net/hzw19920329/article/details/51095413
但是java还有一个是getclass()的方法，返回值是子类就不与父类相等。
