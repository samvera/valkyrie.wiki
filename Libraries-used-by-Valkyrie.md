# DRAFT; awaiting code review

## Draper
[Draper](https://github.com/drapergem/draper) is a decorator library; draper decorators wrap models in a class to add presentation logic in an encapsulated way.

Valkyrie resources [include](https://github.com/samvera-labs/valkyrie/blob/699fc98ef12dc5ecbea4a67b2fa299a5eb11e38f/lib/valkyrie/resource.rb#L18) [Draper::Decoratable](https://github.com/drapergem/draper#making-models-decoratable), which gives them a `decorate` method.

## Dry::Types, Dry::Struct
These are utility libraries from the [dry-rb community](http://dry-rb.org/). They underlie Valyrie's property typing functionality.

[Dry::Types](http://dry-rb.org/gems/dry-types/) powers Valkyrie's data mapping functionality by defining storage-agnostic types which can be cast to storage-specific types on a per-adapter basis. 

[Dry::Struct](http://dry-rb.org/gems/dry-struct/) provides the ability to associate types to attributes; it is the superclass for Valkyrie::Resource and Valkyrie::StorageAdapter::File.

## Reform
[Reform](http://trailblazer.to/gems/reform/) underlies Valkyrie's change sets, providing storage-agnostic validations and change tracking.

## RDF
[Ruby-rdf](https://github.com/ruby-rdf/rdf) allows Valkyrie to read / write data from / to semantic web backends (e.g. fedora).