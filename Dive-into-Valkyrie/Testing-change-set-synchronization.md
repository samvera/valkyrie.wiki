[back to Introduction](Dive-into-Valkyrie)

## Goals

* Understand persisting data with Change Sets.
* Create a Book resource, then:
  * Create/associate a Change Set with it.
  * Persist the changes to the book by syncing the Change Set.

----

## Test Persistence with Change Sets

In rails console...

```ruby
book = Book.new
book_cs = BookChangeSet.new(book)
book_cs.changed? # false
book_cs.title = "Ender's Game"    # update title in the change set
book_cs.changed?                  # true  - tests if anything has changed
book_cs.changed? :title           # true  - tests if the title changed
book_cs.changed? :author          # false - tests if the author changed
book.title # []                   # the book resource remains unchanged
book_cs.sync
book.title # ["Ender's Game"]     # book is updated after sync
book.persisted?                   # false - book is not yet in the database because it was created above

book_cs.save                      # raise no NoMethodError
pg_persister.save(resource: book) # use persister to save resource after syncing
book.persisted?                   # true - book was created in the database by the persister
```

[Previous](Defining-change-set-properties) | [Next](Defining-change-set-validations)
