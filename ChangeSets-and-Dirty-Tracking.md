When making changes to a Valkyrie resource, use a ChangeSet and ChangeSetPersister:

```
change_set = MyChangeSet.new(resource)
change_set.member_ids = [1] # (or more likely change_set.validate(member_ids: [1]))
change_set.changed? # => true
change_set.changed # => {"member_ids" => true}
change_set.changed["member_ids"] # => true
change_set.sync

change_set_persister = ChangeSetPersister.new(
  metadata_adapter: Valkyrie.config.metadata_adapter,
  storage_adapter: Valkyrie.config.storage_adapter
)
updated_resource = change_set_persister.save(change_set: change_set)
```

See [Reform's dirty tracking documentation](http://trailblazer.to/gems/reform/api.html#dirty-tracker).