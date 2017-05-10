# Model Requirements

Requirements for a model can be seen in [https://github.com/projecthydra-labs/valkyrie/blob/master/lib/valkyrie/specs/shared_specs/model.rb](https://github.com/projecthydra-labs/valkyrie/blob/master/lib/valkyrie/specs/shared_specs/model.rb).

A typical model declaration looks like this:

```ruby
# frozen_string_literal: true
class Book
  include Valkyrie::Model
  attribute :id, Valkyrie::ID::Attribute
  attribute :title, UniqueNonBlankArray
  attribute :member_ids, NonBlankArray
end
```

where UniqueNonBlankArray is a custom coercion class used by [Virtus](https://github.com/solnic/virtus#custom-coercions)

```ruby
# frozen_string_literal: true
class UniqueNonBlankArray < Virtus::Attribute
  def coerce(value)
    if !value.respond_to?(:each)
      Array.wrap(value)
    else
      value
    end.select(&:present?).uniq
  end
end
```
# Persistence

## Adapters & Registration

There are a variety of adapters available, and the most common way of using them is to instantiate them and register them with `Valkyrie::Adapter` via a short-name, for access later.

```ruby
  Valkyrie::Adapter.register(
    Valkyrie::Persistence::Memory::Adapter.new,
    :memory
  )
```

When registered, an adapter instance can be recalled via `Valkyrie::Adapter.find`

```ruby
[1] pry(main)> Valkyrie::Adapter.find(:memory)
=> #<Valkyrie::Persistence::Memory::Adapter:0x007fe385d396c0>
```

Adapter instances must respond to two methods, `#persister` and `#query_service`

## Persistence

Persistence in Valkyrie is done by passing an object to a persistence object, which has a defined interface (enforced by the [shared spec](https://github.com/projecthydra-labs/valkyrie/blob/master/lib/valkyrie/specs/shared_specs/persister.rb).)

### Saving an Object

```ruby
adapter = Valkyrie::Adapter.find(:memory) # => #<Valkyrie::Persistence::Memory::Adapter:0x007fe385d396c0>
book = Book.new # => #<Book:0x007fe383479988 @id=nil, @title=[], @member_ids=[]>
book = adapter.persister.save(model: book)
book.id # => #<Valkyrie::ID:0x007fe38353ac78 @id="692ccfd5-414a-42f9-a8d5-c1605e7baef9">
```

### Deleting an Object

```ruby
adapter.delete(model: book)
```

## Query

Queries in Valkyrie are being added as they're needed for the logic of a digital repository, to better enable a wide array of inter-operable backend solutions. Currently, there are only four that are supported by all adapters ([shared spec](https://github.com/projecthydra-labs/valkyrie/blob/master/lib/valkyrie/specs/shared_specs/queries.rb)):

### Find All

Use Case: Re-indexing.

```ruby
adapter.query_service.find_all # => [#<Book:0x007fe383479988>]
```

### Find by ID

Use Case: Finding an object for an item record page.

```ruby
adapter.query_service.find_by(id: Valkyrie::ID.new("692ccfd5-414a-42f9-a8d5-c1605e7baef9"))
  # => #<Book:0x007fe383479988
         @id=#<Valkyrie::ID:0x007fe38353ac78 @id="692ccfd5-414a-42f9-a8d5-c1605e7baef9">,
         @title=[],
         @member_ids=[]>
```

### Find all Members

Use Case: List all members on a record page.

```ruby
child_book = adapter.persister.save(model: Book.new)
parent_book = adapter.persister.save(model: Book.new(member_ids: child_book.id))
adapter.query_service.find_members(model: parent_book) # => [child_book]
```

### Find all Parents

Use Case: Clean-up parent associations when deleting a child.

```ruby
child_book = adapter.persister.save(model: Book.new)
parent_book = adapter.persister.save(model: Book.new(member_ids: child_book.id))
adapter.query_service.find_parents(model: child_book) # => [parent_book]
```