[back to Introduction](Dive-into-Valkyrie)

## Goals

* Configure autoloading for resources for this app.
* Define three custom resources (Book, Page, and CoverArt).
* Test attribute type assignments in custom resources.
* Understand `id` vs. `alternate_ids`.
* Test relationships between resources.

----

Reference: [Valkyrie Documentation Example Resource](https://github.com/samvera/valkyrie/wiki/Persistence#model-requirements) | [supported types](https://github.com/samvera/valkyrie/wiki/Supported-Data-Types) | [using type](https://github.com/samvera/valkyrie/wiki/Using-Types) | [dry-types](https://dry-rb.org/gems/dry-types/1.2/) |

Valkyrie resources take the place of ActiveRecord::Models.  A resource defines the attributes for a persistent object model.  Each attribute is assigned a type and can have modifiers (e.g. of, meta, etc.).  Set and Array are types for multi-valued attributes.  The remaining types are single value types.  See the references above for more information.

## Add autoload for resources

Edit `config/application.rb` and under the line `config.load_defaults 5.2` inside the ValkyriePgDemo module and Application class definition, add the following:

```
config.autoload_paths += %W(#{config.root}/app)
```

This configures the application to autoload from all directories under the `app` directory.

## Defining resources

The following resources will be used throughout the tutorial.  

Create the directory `app/resources` inside your project directory.  Edit `app/resources/book.rb` to contain the following:
```
# frozen_string_literal: true
class Book < Valkyrie::Resource
  attribute :alternate_ids, Valkyrie::Types::Array
              .of(Valkyrie::Types::ID)
  attribute :title, Valkyrie::Types::Set
              .of(Valkyrie::Types::String)
              .meta(ordered: true)
  attribute :author, Valkyrie::Types::Set
              .of(Valkyrie::Types::Strict::String)
              .meta(ordered: true)
  attribute :series, Valkyrie::Types::Strict::String  
  attribute :member_ids, Valkyrie::Types::Array
              .of(Valkyrie::Types::ID).optional
  attribute :cover_art, Valkyrie::Types::Array
              .of(CoverArt)                            
end
```

Edit `app/resources/page.rb` to contain:
```
# frozen_string_literal: true
class Page < Valkyrie::Resource
  attribute :alternate_ids, Valkyrie::Types::Array.of(Valkyrie::Types::ID)
  attribute :page_num, Valkyrie::Types::String          
  attribute :structure, Valkyrie::Types::Strict::String
  attribute :image_id, Valkyrie::Types::ID              # ID of stored file for image
end
```

Edit `app/resources/cover_art.rb` to contain:
```
# frozen_string_literal: true
class CoverArt < Valkyrie::Resource
  attribute :alternate_ids, Valkyrie::Types::Array.of(Valkyrie::Types::ID)
  attribute :artists, Valkyrie::Types::Set.of(Valkyrie::Types::Strict::String)
  attribute :image_id, Valkyrie::Types::ID
end
```

Attribute types:
* `Valkyrie::Types::Array` allows multiple values, including duplicates.  Examples above: `Book.alternate_ids`, `Book.cover_art`
* `Valkyrie::Types::Set` allows multiple values, removing duplicates. Examples above: `Book.author`, `Book.title`
* `Valkyrie::Types::ID` internal identifier used to link Valkyrie resources.  Examples above: `Page.image_id`, `CoverArt.image_id`
* `Valkyrie::Types::String` single value that is expected to be a string
* `Strict` in a type declaration causes an error to be raised when a value doesn't match the specified type.  Example: `Book.series` is declared as `Valkyrie::Types::Strict::String`

| ![info_16](https://cloud.githubusercontent.com/assets/6855473/13064438/c4b95c44-d420-11e5-923b-10cd3b1091e7.png) | NOTE: If an attribute is defined with a Strict type, a value of that type is required.  To allow for a nil value, append `.optional` after the type declaration. | 

Attribute modifiers:
* `.of`: declares the expected type of the elements of a multi-valued attribute.  examples above: `Book.alternate_ids` is an array of `Valkyrie::Types::ID`.  `Book.title` is a set of `Valkyrie::Types::String`.  `Book.cover_art` is an array of `CoverArt` resources.
* `.meta(ordered: true)` maintains order
* `.optional` allows an attribute to have a `nil` value

NOTES:
* `alternate_ids` and `member_ids` are special names that are part of the query service API.  More on these in [Retrieving resources].
* Defining `cover_art` as type `CoverArt` allows the cover art resources to be stored with a book resource instead of as a separate entity.  More on this in [Saving a resource].

### Creating and testing resources and relationships

Run the following in a new rails console (`bundle exec rails console`) to confirm resources are working as expected.

#### Create a resource and test assigning expected and unexpected types

Create a new book.
```
> book = Book.new
```

Try assigning Integers to String typed attributes.
```
> book.title = 1   
 => 1
 > book.title.first.class
 => Fixnum
```

Note that `book.title` is a Fixnum even though the `title` attribute is defined as a String.  This is because basic attribute types indicate the type of value expected for a given attribute, but do not enforce type restrictions.  See [dry-types example usage documentation](https://dry-rb.org/gems/dry-types/1.2/#example-usage) for more information.

Next, try assigning an Integer value to Strict::String typed attributes like author and series.

```
> book.author = 2  
 => Dry::Types::ConstraintError (2 violates constraints (type?(String, 2) failed))
> book.series = 3  
 => Dry::Types::ConstraintError (3 violates constraints (type?(String, 3) failed))
```

Now set values as expected to give us a good resource to work with.  We'll see more on enforcing types and other validations in [Understanding Change Sets] and [Testing change set validations].
```
> book.alternate_ids = 'b1'           
 => "b1"
> book.alternate_ids                  
 => [#<Valkyrie::ID:... @id="b1">]
> book.title = "Sorcerer's Stone"     
 => "Sorcerer's Stone"
> book.title                          
 => ["Sorcerer's Stone"]
> book.title << "Philosopher's Stone"
 => ["Sorcerer's Stone", "Philosopher's Stone"]
> book.author = "J. K. Rowling"       
 => "J. K. Rowling"
> book.author                         
 => ["J. K. Rowling"]
> book.series = "Harry Potter"        
 => "Harry Potter"
> book.series                         
 => "Harry Potter"
```

#### Create resources and assign them as members of another resource

Create a couple of pages with expected values.
```
> page1 = Page.new
> page1.alternate_ids = 'p1'          
 => "p1"
> page1.page_num = 1                  
 => 1
> page1.structure = "title page"      
 => "title page"

> page2 = Page.new
> page2.alternate_ids = 'p2'
> page2.page_num = 2
> page2.structure = "copyright page"

> page3 = Page.new
> page3.alternate_ids = 'p3'
> page3.page_num = 3
> page3.structure = "introduction"
```

Next we will make the pages members of the book.  Normally, you would save the pages before making them a member of another resource.  As a side effect of saving, an id will be assigned to the pages.  

Note that in the example below, we are assigning an id to the page.  For some persistence adapters, this will be fine and they will use the assigned id.  But for others, like Postgres, they have their own way of assigning ids to address defined behaviors in the adapter's data backing such as [primary key constraints](https://www.postgresqltutorial.com/postgresql-primary-key/), and so it is appropriate to delegate this action to the adapter on save.

**As a general good practice, _DON'T_ assign ids.**  We assign ids in the example below only to demonstrate how `member_ids` works.

You can assign `alternate_ids` if an attribute for `alternate_ids` is defined in the resource definition.  As an example, [Hyrax](https://github.com/samvera/hyrax) uses alternate ids to hold the GUIDs created separately by the Hyrax system and which are used as part of the URL for accessing items.

```
> page1.id = "page_1"          
  => "page_1"
> page1.id                     
 => #<Valkyrie::ID:... @id="page_1">
> page2.id = "page_2"
> page3.id = "page_3"
```

Assigning `member_ids` allow operators similar to those supported by Arrays.  
```
> book.member_ids = page1.id   
 => #<Valkyrie::ID:... @id="page_1">
> book.member_ids << page2.id  
 => [#<Valkyrie::ID:... @id="page_1">, #<Valkyrie::ID:... @id="page_2">]
```

Assign the last page by setting it to the page resource instead of the page resource's id.  Notice that the page resource was coerced to its id.
```
> book.member_ids << page3     
 => [#<Valkyrie::ID:... @id="page_1">, #<Valkyrie::ID:... @id="page_2">, #<Valkyrie::ID:... @id="page_3">]
```

#### Create a resource and include the full resource in another resource

Create a cover art resource for the book.

First, try creating with the wrong attribute name, in this case `artist` instead of `artists`.  Notice that the value of `artist` is **not** used in the resource, and the value of `artists` is an empty array.  

```
> cover_art = CoverArt.new(alternate_ids: 'ca1', artist: 'Mary GrandPré')
 => #<CoverArt id=nil internal_resource="CoverArt" created_at=nil updated_at=nil new_record=true alternate_ids=[#<Valkyrie::ID:... @id="ca1">] artists=[] image_id=nil>
```

Now, create the cover art resource using the correct attribute name for `artists`.  Notice that a value is not supplied for `image_id`, so the value is `nil`.
```
> cover_art = CoverArt.new(alternate_ids: 'ca1', artists: 'Mary GrandPré')
 => #<CoverArt id=nil internal_resource="CoverArt" created_at=nil updated_at=nil new_record=true alternate_ids=[#<Valkyrie::ID:... @id="ca1">] artists=["Mary GrandPré"] image_id=nil>
```

Let's try and assign the cover art the same way we did member_ids.  Notice that it tries to coerce the cover art's id into an instance of CoverArt and raises an exception when it fails.
```
> cover_art.id = 'cover_art1'
> book.cover_art = cover_art.id
 => Dry::Struct::Error ([CoverArt.new] can't convert Valkyrie::ID into Hash)
```

When correctly setting the cover art on the book resource, the entire object is copied into the book resource.
```
> book.cover_art = cover_art
> book.cover_art
 => [#<CoverArt id='cover_art1' internal_resource="CoverArt" created_at=nil updated_at=nil new_record=true alternate_ids=[#<Valkyrie::ID:... @id="ca1">] artists=["Mary GrandPré"] image_id=nil>]
```

One last thing to notice, updating the cover_art resource also updates cover_art in the book.
```
> cover_art.artists += ["Kazu Kibuishi", "Brian Selznick"]
# ["Mary GrandPré", "Kazu Kibuishi", "Brian Selznick"]

> book.cover_art
 => [#<CoverArt id=nil internal_resource="CoverArt" created_at=nil updated_at=nil
 new_record=true alternate_ids=[#<Valkyrie::ID:... @id="cv1">]
 artists=["Mary GrandPré", "Kazu Kibuishi", "Brian Selznick"] image_id=nil>]
```

Reflected in the book...
```
> book.cover_art
 => [#<CoverArt id=nil internal_resource="CoverArt" created_at=nil updated_at=nil
new_record=true alternate_ids=[#<Valkyrie::ID:0x007fa7ef72bf20 @id="ca1">]
artists=["Mary GrandPré", "Kazu Kibuishi", "Brian Selznick"] image_id=nil>]

> book.cover_art.first.artists
 => ["Mary GrandPré", "Kazu Kibuishi", "Brian Selznick"]
```

Potential advanced exercise: How would you update a specific cover_art resource saved in the book's Array of cover_art resources?

----

[Previous](Configuring-app-to-use-Valkyrie-with-Postgres) | [Next](Saving-a-resource)
