**User activity Logs: **Using interceptors
Calling Java from Database Triggers

http://docs.oracle.com/cd/A87860_01/doc/java.817/a81358/04_call2.htm

Check below by keeping lazy=false& true and see changes
User user = (User) session.createCriteria(User.class)
                .setFetchMode("permissions", FetchMode.JOIN)
                .add( Restrictions.idEq(userId) )
                .uniqueResult();


**statelesssession** which doesnot implement firstlevel cache
StatelessSession session = sessionFactory.openStatelessSession();
Transaction tx = session.beginTransaction();
   
ScrollableResults customers = session.getNamedQuery("GetCustomers")
    .scroll(ScrollMode.FORWARD_ONLY);
while ( customers.next() ) {
    Customer customer = (Customer) customers.get(0);
    customer.updateStuff(...);
    session.update(customer);
}
   
tx.commit();
session.close();
