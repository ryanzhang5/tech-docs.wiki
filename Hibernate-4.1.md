[documentation](http://docs.jboss.org/hibernate/orm/4.1/manual/en-US/html_single)

public void persist(Object object);

Make a transient instance persistent. This operation cascades to associated instances if the association is mapped with cascade="persist"

public Serializable save(Object object);
Persist the given transient instance, first assigning a generated identifier. (Or using the current value of the identifier property if the assigned generator is used.) This operation cascades to associated instances if the association is mapped with cascade="save-update"

## inverse


```
    1,
     <set name="players" cascade="all" lazy="true" inverse="true">
          <key column="team_id"></key>
           <one-to-many class="org.hibernate.hduo.Player" />
     </set>
     
    <many-to-one name="team" column="team_id" class="org.hibernate.hduo.Team"
			lazy="false" cascade="all" />


     Team team = new Team("team1"); 
     Player p1 = new Player("p1"); Player
     p2 = new Player("p2");
     team.getPlayers().add(p1); 
     team.getPlayers().add(p2);
     session.save(team);

     team_id will be null, because player not team will maintain the relation

    2,
     <set name="players" cascade="all" lazy="true" inverse="true"> 
     <key  column="team_id"> </key> 
     <one-to-many  class="org.hibernate.hduo.Player" /> 
     </set>
 
    <many-to-one name="team" column="team_id"  class="org.hibernate.hduo.Team" lazy="false" cascade="all" />
 
    Team team = new Team("team1"); 
    Player p1 = new Player("p1"); 
    Player p2 = new Player("p2");
    p1.setTeam(team);
    p2.setTeam(team);
    session.save(p1);
    session.save(p2);
 
    this will work because player keeps the relation, of course from many-to-one side, cascade should be "all"



   3,
     <set name="players" cascade="all" lazy="true" inverse="false">
     <key column="team_id"></key>
     <one-to-many class="org.hibernate.hduo.Player" />
     </set>

     <many-to-one name="team" column="team_id" class="org.hibernate.hduo.Team"
		lazy="false" cascade="all" />

 
                Team team = new Team("team11");
		Player p1 = new Player("p11");
		Player p2 = new Player("p22");
		team.getPlayers().add(p1);
		team.getPlayers().add(p2);
		session.save(team);
  
          this will work, because now team keeps relation now.and we will get additional update command

    Hibernate: insert into Team (name) values (?)
    Hibernate: insert into Player (name, team_id) values (?, ?)
    Hibernate: insert into Player (name, team_id) values (?, ?)
    Hibernate: insert into Player (name, team_id) values (?, ?)
    Hibernate: update Player set team_id=? where id=?
    Hibernate: update Player set team_id=? where id=?
    Hibernate: update Player set team_id=? where id=?


     4,
         @OneToMany(fetch=FetchType.LAZY,cascade=CascadeType.ALL,mappedBy="team"
         @JoinColumn(name="team_id")
         public Set<Player> getPlayers() {
             return players;
         }

     a,mappedBy is same as inverse="true", @JoinColumn(name="team_id") is same as inverse="false",if we    
     have both of them, we will get error as below:
     testInsert(org.hibernate.hduo.HibernateTest): Associations marked as mappedBy must not define database
     mappings like @JoinTabler @JoinColumn: org.hibernate.hduo.Team.players
     b,if we have no mappedBy and JoinColumn, we will have a team_player table.


        @ManyToOne(fetch = FetchType.LAZY, cascade = CascadeType.ALL)
        @JoinColumn(name = "team_id")
        public Team getTeam() {
	    return team;
	}
```


## performance

We get n+1 queries in total if we have n Teams,the first query is to get all team, and the left n queries are query players for every team. 
```
   List<Team> teams = (List<Team>) session.createQuery("from Team").list();
		for (Team team : teams) {
			for (Player player : team.getPlayers()) {
				System.out.println(player.getName());
			}
		}

Hibernate: select team0_.id as id1_, team0_.name as name1_ from Team team0_

Hibernate: select players0_.team_id as team3_1_1_, players0_.id as id1_, players0_.id 
as id2_0_, players0_.name as name2_0_, players0_.team_id as team3_2_0_ from Player players0_ 
where players0_.team_id=?

Hibernate: select players0_.team_id as team3_1_1_, players0_.id as id1_, players0_.id 
as id2_0_, players0_.name as name2_0_, players0_.team_id as team3_2_0_ from Player players0_ 
where players0_.team_id=?


```

Solution


One way to improve this is to define that Hibernate loads the chapters in batches. Here is the mapping:


Annotations
```
    OneToMany(cascade = CascadeType.ALL) 
    @JoinColumn(nullable = false) 
    @BatchSize(size = 4) 
    private Set<Chapter> chapters = new HashSet<Chapter>(); 
```
XML

```
    <set name="chapters" batch-size="4">
      <key column="book_id"></key>
      <one-to-many/>  
    </set> 
```

When iterating through 10 books, Hibernate will load the chapters for the first four, the next four and the last two books together in a single query. This is possible because the java.util.List returned by Hibernate is bewitched. Take the sample code of this chapter and play around with the batchsize in the method efficientBatchSizeForRelation in the class PerformanceTest.

The best size of the batch size is the number of entries you print normally on the screen. If you print a book and print only the first 10 chapters, then this could be your batch size.


It is possible to set a default for all relations in the Hibernate configuration.

```
    <property name="default_batch_fetch_size">4</property>
```

## hibernate.jdbc.fetch_size	
A non-zero value determines the JDBC fetch size (calls Statement.setFetchSize()).
## hibernate.jdbc.batch_size	
A non-zero value enables use of JDBC2 batch updates by Hibernate. e.g. recommended values between 5 and 30

# Fetching Strategies
There are four fetching strategies

1. fetch-"join" = Disable the lazy loading, always load all the collections and entities.
2. fetch-"select" (default) = Lazy load all the collections and entities.
3. batch-size="N" = Fetching up to ‘N’ collections or entities, *Not record*.
4. fetch-"subselect" = Group its collection into a sub select statement.

For detail explanation, you can check on the Hibernate documentation.

Fetching Strategies Examples
Here's a "one-to-many relationship" example for the fetching strategies demonstration. A stock is belong to many stock daily records.

Example to declare fetch strategies in XML file
```
<hibernate-mapping>
    <class name="com.mkyong.common.Stock" table="stock">
        <set name="stockDailyRecords"  cascade="all" inverse="true" 
            table="stock_daily_record" batch-size="10" fetch="select">
            <key>
                <column name="STOCK_ID" not-null="true" />
            </key>
            <one-to-many class="com.mkyong.common.StockDailyRecord" />
        </set>
    </class>
</hibernate-mapping>
```
Example to declare fetch strategies in annotation

```
@Entity
@Table(name = "stock", catalog = "mkyong")
public class Stock implements Serializable{
...
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "stock")
	@Cascade(CascadeType.ALL)
	@Fetch(FetchMode.SELECT)
        @BatchSize(size = 10)
	public Set<StockDailyRecord> getStockDailyRecords() {
		return this.stockDailyRecords;
	}
...
}
```
Let explore how fetch strategies affect the Hibernate generated SQL statement.

## Fetch="Select" Or @Fetch(FetchMode.SELECT)
This is the default fetching strategy. it enabled the lazy loading of all it’s related collections. Let see the example…


Stock stock = (Stock)session.get(Stock.class, 114); 
Set sets = stock.getStockDailyRecords();
 
for ( Iterator iter = sets.iterator();iter.hasNext(); ) { 
      StockDailyRecord sdr = (StockDailyRecord) iter.next();
      System.out.println(sdr.getDailyRecordId());
      System.out.println(sdr.getDate());
}

Output

Hibernate: 
    select ...from mkyong.stock
    where stock0_.STOCK_ID=?
 
Hibernate: 
    select ...from mkyong.stock_daily_record
    where stockdaily0_.STOCK_ID=?
Hibernate generated two select statements

1. Select statement to retrieve the Stock records -session.get(Stock.class, 114)
2. Select its related collections – sets.iterator()


 
## Fetch="Join" Or @Fetch(FetchMode.JOIN)
The "join" fetching strategy will disabled the lazy loading of all it's related collections. Let see the example…

//call select from stock and stock_daily_record
Stock stock = (Stock)session.get(Stock.class, 114); 
Set sets = stock.getStockDailyRecords();
 
//no extra select
for ( Iterator iter = sets.iterator();iter.hasNext(); ) { 
      StockDailyRecord sdr = (StockDailyRecord) iter.next();
      System.out.println(sdr.getDailyRecordId());
      System.out.println(sdr.getDate());
}
Output

Hibernate: 
    select ...
    from
        mkyong.stock stock0_ 
    left outer join
        mkyong.stock_daily_record stockdaily1_ 
            on stock0_.STOCK_ID=stockdaily1_.STOCK_ID 
    where
        stock0_.STOCK_ID=?
Hibernate generated only one select statement, it retrieve all its related collections when the Stock is initialized. -session.get(Stock.class, 114)

1. Select statement to retrieve the Stock records and outer join its related collections.

## Batch-Size="10″ Or @BatchSize(Size = 10)
This 'batch size' fetching strategy is always misunderstanding by many Hibernate developers. Let see the *misunderstand* concept here…

Stock stock = (Stock)session.get(Stock.class, 114); 
Set sets = stock.getStockDailyRecords();
 
for ( Iterator iter = sets.iterator();iter.hasNext(); ) { 
      StockDailyRecord sdr = (StockDailyRecord) iter.next();
      System.out.println(sdr.getDailyRecordId());
      System.out.println(sdr.getDate());
}
What is your expected result, is this per-fetch 10 records from collection? See the output
Output

Hibernate: 
    select ...from mkyong.stock
    where stock0_.STOCK_ID=?
 
Hibernate: 
    select ...from mkyong.stock_daily_record
    where stockdaily0_.STOCK_ID=?
The batch-size did nothing here, it is not how batch-size work. See this statement.

**_The batch-size fetching strategy is not define how many records inside in the collections are loaded. Instead, it defines how many collections should be loaded._**
— Repeat N times until you remember this statement —
Another example
Let see another example, you want to print out all the stock records and its related stock daily records (collections) one by one.

List<Stock> list = session.createQuery("from Stock").list();
 
for(Stock stock : list){
 
    Set sets = stock.getStockDailyRecords();
 
    for ( Iterator iter = sets.iterator();iter.hasNext(); ) { 
            StockDailyRecord sdr = (StockDailyRecord) iter.next();
            System.out.println(sdr.getDailyRecordId());
            System.out.println(sdr.getDate());
    }
}
No batch-size fetching strategy
Output

Hibernate: 
    select ...
    from mkyong.stock stock0_
 
Hibernate: 
    select ...
    from mkyong.stock_daily_record stockdaily0_ 
    where stockdaily0_.STOCK_ID=?
 
Hibernate: 
    select ...
    from mkyong.stock_daily_record stockdaily0_ 
    where stockdaily0_.STOCK_ID=?
 
Keep repeat the select statements....depend how many stock records in your table.
If you have 20 stock records in the database, the Hibernate’s default fetching strategies will generate 20+1 select statements and hit the database.

1. Select statement to retrieve all the Stock records.
2. Select its related collection
3. Select its related collection
4. Select its related collection
….
21. Select its related collection

The generated queries are not efficient and caused a serious performance issue.

Enabled the batch-size=’10′ fetching strategy
Let see another example with batch-size=’10′ is enabled.
Output

Hibernate: 
    select ...
    from mkyong.stock stock0_
 
Hibernate: 
    select ...
    from mkyong.stock_daily_record stockdaily0_ 
    where
        stockdaily0_.STOCK_ID in (
            ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
        )
Now, Hibernate will per-fetch the collections, with a select *in* statement. If you have 20 stock records, it will generate 3 select statements.

1. Select statement to retrieve all the Stock records.
2. Select In statement to per-fetch its related collections (10 collections a time)
3. Select In statement to per-fetch its related collections (next 10 collections a time)

With batch-size enabled, it simplify the select statements from 21 select statements to 3 select statements.

## Fetch="Subselect" Or @Fetch(FetchMode.SUBSELECT)
This fetching strategy is enable all its related collection in a sub select statement. Let see the same query again..

List<Stock> list = session.createQuery("from Stock").list();
 
for(Stock stock : list){
 
    Set sets = stock.getStockDailyRecords();
 
    for ( Iterator iter = sets.iterator();iter.hasNext(); ) { 
            StockDailyRecord sdr = (StockDailyRecord) iter.next();
            System.out.println(sdr.getDailyRecordId());
            System.out.println(sdr.getDate());
    }
}
Output

Hibernate: 
    select ...
    from mkyong.stock stock0_
 
Hibernate: 
    select ...
    from
        mkyong.stock_daily_record stockdaily0_ 
    where
        stockdaily0_.STOCK_ID in (
            select
                stock0_.STOCK_ID 
            from
                mkyong.stock stock0_
        )
With "subselect" enabled, it will create two select statements.

1. Select statement to retrieve all the Stock records.
2. Select all its related collections in a sub select query.
	