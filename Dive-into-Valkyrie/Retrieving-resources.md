[back to Introduction](Dive-into-Valkyrie)

## Goals

* Using a query service:
  * Find a resource by its ID.
  * Find a resource by an alternate ID.
  * Find all resources of a specific model.
  * Find all members of a parent resource, and the parent of a member resource.
* Understand other relationships.
* Understand custom queries.

----

Reference: [Valkyrie Query Documentation](https://github.com/samvera/valkyrie/wiki/Queries) | [Valkyrie Custom Query Documentation](https://github.com/samvera/valkyrie/wiki/Queries#custom-queries) | [postgres query_service](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/persistence/postgres/query_service.rb) | [shared specs](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/specs/shared_specs/queries.rb)

**Terminology**

* **query service** - provides methods for the [standard set of queries](#List-of-all-standard-query-methods) for finding resources
* **custom query** - additional query methods written in your app following the [custom query pattern](#custom-queries) that are not part of the standard set of queries 

**Characteristics**
* code example of [postgres query_service](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/persistence/postgres/query_service.rb) for an example implementation of a query service
* code examples of [shared specs for queries](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/specs/shared_specs/queries.rb) tests demonstrating expected function of query service methods
* see [Valkyrie Query Documentation](https://github.com/samvera/valkyrie/wiki/Queries) for the list of queries supported by all adapters


All the examples in this section assume that you completed the examples under [[Saving a resource]].  If you went beyond the examples, you may see additional results beyond those shown for each example.

#### Finding a resource by `id`

To find the book by its id, you can either pass the string representation of the ID or the instance of `Valkyrie::ID`.

Substitute the actual id assigned during [[Saving a resource] for _AN_ID_ASSIGNED_BY_POSTGRES_.
```ruby
> book = ValkyriePgDemo.pg_query_service.find_by(id: '_AN_ID_ASSIGNED_BY_POSTGRES_')
> book.id
  => #<Valkyrie::ID:... @id="_AN_ID_ASSIGNED_BY_POSTGRES_">
> same_book = ValkyriePgDemo.pg_query_service.find_by(id: book.id)
> book == same_book
  => true
> book.persisted?   
  => true
> book.title
  => ['Free Fall']
> book.title = "Lullaby Town"
> book.title
  => ["Lullaby Town"]
> book.persisted?
  => true # persisted? indicates only that the resource is known to exist in the database
> book == same_book
  => false # since the title was changed in book, but not same_book
```

NOTE: Since `book` with the new title wasn't persisted again (even though the `persisted?` method is returning `true`), the database continues to have the original title `['Free Fall']`.

#### Finding a resource by `alternate_ids`

`alternate_ids` is a special attribute name which the query service knows about.  There are methods defined to retrieve resources by an alternate id.

The book resource was saved with `alternate_ids` `[#<Valkyrie::ID:0x00007fbf9c08e770 @id="b1">]`.

```ruby
> book = ValkyriePgDemo.pg_query_service.find_by_alternate_identifier(alternate_identifier: 'b1')
> book.id
  => #<Valkyrie::ID:... @id="_AN_ID_ASSIGNED_BY_POSTGRES_">
> book.title
  => ["Free Fall"]
```

#### Finding all resources by model

To find all books, get all resources for a model.

```ruby
> books = ValkyriePgDemo.pg_query_service.find_all_of_model(model: Book)
> books.each { |b| puts("class: #{b.class}    title: #{b.title}") }        
  => class: Book    title: ["Free Fall"]
```

#### Finding based on `member_ids` relationship

`member_ids` is a special attribute name which the query service knows about.  There are methods defined to retrieve members and their parents.

|   |
| - |
| ![warning_16](https://cloud.githubusercontent.com/assets/6855473/13064698/3f110292-d423-11e5-9769-65c0d1e7d41d.png) If you've been playing around a bit, your objects for book and page may not have membership as expected.  You can look in the database for book with members.  Use `find_by(id:)` described above to set book.  You can do something similar for page. |

```ruby
> child_pages = ValkyriePgDemo.pg_query_service.find_members(resource: book)
> child_pages.each { |p| puts("class: #{p.class}    page_num: #{p.page_num}    structure: #{p.structure}") }
class: Page    page_num: 1    structure: title page
  => nil
> parent_books = ValkyriePgDemo.pg_query_service.find_parents(resource: page)
> parent_books.each { |b| puts("class: #{b.class}    title: #{b.title}") }        
class: Book    title: ["Free Fall"]
  => nil
```

#### Finding based on other relationships

There are methods to find other relationships between resources that are maintained in attributes other than member_ids.  See [#find_references_by](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/specs/shared_specs/queries.rb#L227-L276) and [#find_inverse_references](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/specs/shared_specs/queries.rb#L278-L338) in the shared specs for details on how they work.

#### List of all standard query methods

You can see the list of all queries that each data source adapter should support in [shared_specs/queries](https://github.com/samvera/valkyrie/blob/v2.0.0/lib/valkyrie/specs/shared_specs/queries.rb#L25-L34)

#### Custom Queries

Reference: [Custom queries in Valkyrie wiki documentation](https://github.com/samvera/valkyrie/wiki/Queries#custom-queries)

You may want to add additional queries beyond the standard set of queries.  Some reasons why you may want to implement custom queries:

* complex query that can be completed with the standard set of queries and is used in multiple places in the app
* simple or complex queries that cannot be completed with the standard set of queries.  NOTE: In this case, you will need to implement these queries for each adapter your app supports.


----

[Previous](Saving-a-resource) | [Next](Understanding-change-sets)
