[back to Introduction](Dive-into-Valkyrie)

## Goals

* Test validation by creating a new resource and saving with the Change Set validators.
* Test validation by editing an existing resource and saving with Change Set validators.

----

## Test Validation with Change Sets

In rails console...   

Test validate new resource with change sets

```ruby
book_cs = BookChangeSet.new(Book.new)
book_cs.title = "Ender's Game"
book = book_cs.save

saved_book = ValkyriePgDemo.pg_persister.save(resource: book)
book.id # nil
saved_book.id # #<Valkyrie::ID:0x00007faf9bb499a0 @id="ad494304-ca12-42d6-a28b-34e60d63fb92">

retrieved_book = ValkyriePgDemo.pg_query_service.find_by(id: saved_book.id)
retrieved_book.title # ['Free Fall']
```

test edit existing resource with change sets
```ruby
book_cs = BookChangeSet.new(Book.new)
book_cs.title = "Ender's Game"
book = book_cs.save

saved_book = ValkyriePgDemo.pg_persister.save(resource: book)
book.id # nil
saved_book.id # #<Valkyrie::ID:0x00007faf9bb499a0 @id="ad494304-ca12-42d6-a28b-34e60d63fb92">

retrieved_book = ValkyriePgDemo.pg_query_service.find_by(id: saved_book.id)
retrieved_book.title # ['Free Fall']
```

[Previous](Defining-change-set-validations) | [Next](Using-change-sets-with-forms)
