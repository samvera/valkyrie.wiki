```ruby
fedora = Valkyrie::MetadataAdapter.find(:fedora)
postgres = Valkyrie::MetadataAdapter.find(:postgres)

fedora.query_service.find_all.each do |resource|
  postgres.persister.save(resource: resource)
end
```