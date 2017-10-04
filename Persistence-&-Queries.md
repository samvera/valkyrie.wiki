# Model Requirements

Requirements for a model can be seen in
[https://github.com/samvera-labs/valkyrie/blob/master/valkyrie/lib/valkyrie/specs/shared_specs/resource.rb](https://github.com/samvera-labs/valkyrie/blob/master/valkyrie/lib/valkyrie/specs/shared_specs/resource.rb).

A typical model declaration looks like this:

```ruby
# frozen_string_literal: true
class Book < Valkyrie::Resource
  attribute :id, Valkyrie::Types::ID.optional
  attribute :title, Valkyrie::Types::Set.optional
  attribute :member_ids, Valkyrie::Types::Array
end
```

where Valkyrie::Types::Set is a Valkyrie type implemented via [Dry-Types](https://github.com/dry-rb/dry-types)

# Persistence

## Metadata Adapters & Registration

There are a variety of metadata adapters available, and the most common way of
using them is to instantiate them and register them with `Valkyrie::MetadataAdapter` via a short-name, for access later.

```ruby
Valkyrie::MetadataAdapter.register(
  Valkyrie::Persistence::Memory::MetadataAdapter.new,
  :memory
)
```

When registered, an adapter instance can be recalled via `Valkyrie::MetadataAdapter.find`

```ruby
[1] pry(main)> Valkyrie::MetadataAdapter.find(:memory)
=> #<Valkyrie::Persistence::Memory::MetadataAdapter:0x007fa6ec031bd8>
```

Metadata Adapter instances must respond to two methods, `#persister` and `#query_service`

## Persistence

Persistence in Valkyrie is done by passing an object to a persistence object,
which has a defined interface (enforced by the [shared
spec](https://github.com/samvera-labs/valkyrie/blob/master/valkyrie/lib/valkyrie/specs/shared_specs/persister.rb).)

### Saving an Object

```ruby
metadata_adapter = Valkyrie::MetadataAdapter.find(:memory)
book = Book.new # => #<Book:0x007fe383479988 @id=nil, @title=[], @member_ids=[]>
book = metadata_adapter.persister.save(resource: book)
book.id # => #<Valkyrie::ID:0x007fe38353ac78 @id="692ccfd5-414a-42f9-a8d5-c1605e7baef9">
```

### Deleting an Object

```ruby
metadata_adapter.persister.delete(resource: book)

```

### Deleting all Objects
```ruby
metadata_adapter.persister.wipe!

```

## Query

Queries in Valkyrie are being added as they're needed for the logic of a digital
repository, to better enable a wide array of inter-operable backend solutions.
Currently, there are only seven that are supported by all adapters ([shared
spec](https://github.com/samvera-labs/valkyrie/blob/master/valkyrie/lib/valkyrie/specs/shared_specs/queries.rb)):

### Find All

Use Case: Re-indexing.

```ruby
metadata_adapter.query_service.find_all # => [#<Book:0x007fe383479988>]
```

### Find all of model

Use Case: Populate a collection drop-down with all available collections.

```ruby
collection = metadata_adapter.persister.save(resource: Collection.new)
metadata_adapter.query_service.find_all_of_model(model: Collection) # => [collection]
```

### Find by ID

Use Case: Finding an object for an item record page.

```ruby
metadata_adapter.query_service.find_by(id: Valkyrie::ID.new("692ccfd5-414a-42f9-a8d5-c1605e7baef9"))
  # => #<Book:0x007fe383479988
         @id=#<Valkyrie::ID:0x007fe38353ac78 @id="692ccfd5-414a-42f9-a8d5-c1605e7baef9">,
         @title=[],
         @member_ids=[]>
```

### Find all Members

Use Case: List all members on a record page.

```ruby
child_book = metadata_adapter.persister.save(resource: Book.new)
parent_book = metadata_adapter.persister.save(resource: Book.new(member_ids: child_book.id))
metadata_adapter.query_service.find_members(resource: parent_book) # => [child_book]
```

### Find all Parents

Use Case: Clean-up parent associations when deleting a child.

```ruby
child_book = metadata_adapter.persister.save(resource: Book.new)
parent_book = metadata_adapter.persister.save(resource: Book.new(member_ids: child_book.id))
metadata_adapter.query_service.find_parents(resource: child_book) # => [parent_book]
```

### Find References By

Use Case: Find associated objects by a property, but not in order.

```ruby
referenced_book = metadata_adapter.persister.save(resource: Book.new)
book = metadata_adapter.persister.save(resource: Book.new(referenced_book_id:
referenced_book.id))
metadata_adapter.query_service.find_references_by(resource: book, property: :referenced_book_id) # => [referenced_book]
```

### Find Inverse References By

Use Case: Find everything that references me, so I can clean them up when being
deleted.

```ruby
referenced_book = metadata_adapter.persister.save(resource: Book.new)
book = metadata_adapter.persister.save(resource: Book.new(referenced_book_id:
referenced_book.id))
metadata_adapter.query_service.find_inverse_references_by(resource: referenced_book, property: :referenced_book_id) # => [book]

```