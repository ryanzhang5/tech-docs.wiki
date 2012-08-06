public void persist(Object object);

Make a transient instance persistent. This operation cascades to associated instances if the association is mapped with cascade="persist"

public Serializable save(Object object);
Persist the given transient instance, first assigning a generated identifier. (Or using the current value of the identifier property if the assigned generator is used.) This operation cascades to associated instances if the association is mapped with cascade="save-update"


## performance

The following code printing the books will create one SQL query per book to initialize the chapters. We get 1+n queries in total. One for the books and n for the chapters, if we have n books.

`for (Book book : books) { 
   int totalLength = 0; 
   for (Chapter chapter : book.getChapters()) { 
      totalLength += (chapter.getContent() != null ? 
      chapter.getContent().length() : 0); 
   } 
   log.info("Length of all chapters: " + totalLength); 
}` 

Solution


One way to improve this is to define that Hibernate loads the chapters in batches. Here is the mapping:


Annotations
`OneToMany(cascade = CascadeType.ALL) <br>JoinColumn(nullable = false) 
@BatchSize(size = 4) 
private Set<Chapter> chapters = new HashSet<Chapter>(); 
`
XML

`<set name="chapters" batch-size="4">
  <key column="book_id"></key>
  <one-to-many/>  
</set> `

When iterating through 10 books, Hibernate will load the chapters for the first four, the next four and the last two books together in a single query. This is possible because the java.util.List returned by Hibernate is bewitched. Take the sample code of this chapter and play around with the batchsize in the method efficientBatchSizeForRelation in the class PerformanceTest.

The best size of the batch size is the number of entries you print normally on the screen. If you print a book and print only the first 10 chapters, then this could be your batch size.


It is possible to set a default for all relations in the Hibernate configuration.

`<property name="default_batch_fetch_size">4</property>`

## hibernate.jdbc.fetch_size	
A non-zero value determines the JDBC fetch size (calls Statement.setFetchSize()).
## hibernate.jdbc.batch_size	
A non-zero value enables use of JDBC2 batch updates by Hibernate. e.g. recommended values between 5 and 30
	