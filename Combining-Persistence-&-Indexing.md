A common use case is to save an object to a canonical datastore, while at the same time indexing the object to keep search functionality current. You can do this using a [`Valkyrie::Persistence::CompositePersister`](https://github.com/samvera-labs/valkyrie/blob/master/lib/valkyrie/persistence/composite_persister.rb) and giving it your two back-ends, e.g.:

```ruby
# in config/initializers/valkyrie.rb
Valkyrie::MetadataAdapter.register(
  Valkyrie::AdapterContainer.new(
    persister: Valkyrie::Persistence::CompositePersister.new(
      Valkyrie.config.metadata_adapter.persister,
      Valkyrie::MetadataAdapter.find(:index_solr).persister
    ),
    query_service: Valkyrie.config.metadata_adapter.query_service
  ),
  :my_composite_persister
)
```

When you `save` or `save all` to the composite persister, your resource/s will be saved to both back-ends concurrently.

If you want to write your own adapter, a nice addition to this strategy is to combine the composite persister with a [`Valkyrie::Persistence::BufferedPersister`](https://github.com/samvera-labs/valkyrie/blob/master/lib/valkyrie/persistence/composite_persister.rb). This allows you to save all your updates to the datastore while keeping them in memory. When the datastore saves are finished, you can write all the updates at once to your indexer, which can be more efficient. See [an example of such a persister in Figgy](https://github.com/pulibrary/figgy/blob/d44ee864d4bd6feb37505877d5777f4d4626f585/app/adapters/indexing_adapter.rb)

## Write-Only & Indexing

The default Solr adapter has a "write_only" mode which doesn't map the indexed Solr response back to a resource. This results in a roughly 15% performance improvement and is useful in cases, like this, where you don't need the return value of the persister.

```ruby
# in config/initializers/valkyrie.rb
Valkyrie::MetadataAdapter.register(
  Valkyrie::AdapterContainer.new(
    persister: Valkyrie::Persistence::CompositePersister.new(
      Valkyrie.config.metadata_adapter.persister,
      Valkyrie::Persistence::Solr::MetadataAdapter.new(
        connection: Blacklight.default_index.connection,
        write_only: true
      )
    ),
    query_service: Valkyrie.config.metadata_adapter.query_service
  ),
  :my_composite_persister
)
```