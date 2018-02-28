# DRAFT; awaiting code review

## Draper
[Draper](https://github.com/drapergem/draper) is a decorator library; draper decorators wrap models in a class to add presentation logic in an encapsulated way.

Valkyrie resources [include](https://github.com/samvera-labs/valkyrie/blob/699fc98ef12dc5ecbea4a67b2fa299a5eb11e38f/lib/valkyrie/resource.rb#L18) [Draper::Decoratable](https://github.com/drapergem/draper#making-models-decoratable), which gives them a `decorate` method.

## Dry::Types, Dry::Struct
These are utility libraries from the [http://dry-rb.org/](dry-rb community). They underlie Valyrie's property typing functionality.

[http://dry-rb.org/gems/dry-types/](Dry::Types) powers Valkyrie's data mapping functionality by defining storage-agnostic types which can be cast to storage-specific types on a per-adapter basis. 

[http://dry-rb.org/gems/dry-struct/](Dry::Struct) provides the ability to associate types to attributes; it is the superclass for Valkyrie::Resource and Valkyrie::StorageAdapter::File.

## Reform
[http://trailblazer.to/gems/reform/](Reform) underlies Valyrie's change sets, providing storage-agnostic validations and change tracking.

## RDF
[https://github.com/ruby-rdf/rdf](Ruby-rdf) allows Valkyrie to read / write data from / to semantic web backends (e.g. fedora).