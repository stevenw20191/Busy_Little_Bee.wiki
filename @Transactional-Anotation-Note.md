1. What is the difference between defining @Transactional on class vs method
  - @Transactionalon a class applies to each method on the service. It is a shortcut. Typically, you can set @Transactional(readonly = true) on a service class, if you know that all methods will access the repository layer. You can then override the behavior with @Transactional on methods performing changes in your model. 
  - In case 1 @Transactional is applied to every individual method. In case 2 @Transactional is only applied to method2(), not on method1()

Case 1: - Invoking method1() -> a transaction is started. When method1() calls method2() no new transaction is started, because there is already one

Case 2: - Invoking method1() -> no transaction is started. When method1() calls method2() NO new transaction is started. This is because @Transactional does not work when calling a method from within the same class. It would work if you would call method2() from another class.