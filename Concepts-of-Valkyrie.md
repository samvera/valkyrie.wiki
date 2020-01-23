[Dive into Valkyrie Tutorial](Dive-into-Valkyrie)

---

## Concepts of Valkyrie

* ### Data mapper
  * A data access layer that orchestrates read/write of data between a data backing store (for instance in Valkyrie, a Postgres database) for storage and persistence, and a representation layer for the data in-memory (for instance in Valkyrie, Solr).  **Valkyrie is a data mapper that coordinates this flow of data.**  More information can be found in the Frequently Asked Questions at [What is Valkyrie?](https://github.com/samvera/valkyrie/wiki/Frequently-Asked-Questions#what-is-valkyrie).

* ### Mapper / Adapter
  * Data mapping tools that support read/write operations between different storage classes.  Persisters and query services are defined in adapters in Valkyrie, conforming to the Adapter interface design pattern. **Metadata adapters** deal with the data describing an object.  **Storage adapters** deal with files associated with an object.

* ### Resource
  * A representation of the attributes of a persistent object model.  In Valkyrie, these can be regarded as a replacement for ActiveRecord models.  See [Understanding resources](https://github.com/samvera/valkyrie/wiki/Understanding-resources) for more information, and [Supported Data Types](https://github.com/samvera/valkyrie/wiki/Supported-Data-Types) for all supported data types for resource attributes. Attributes defined as `Valkyrie::ID` are used to link Valkyrie resources.

* ### Changeset
  * A method for grouping a set of changes to be applied to the properties of a Valkyrie resource.  ChangeSets can be used to validate a set of updates to be applied to a resource's properties and tracking changes to a resource.  See [ChangeSets and Dirty Tracking](https://github.com/samvera/valkyrie/wiki/ChangeSets-and-Dirty-Tracking) for more information.

* ### Persister
  * Metadata adapters that can create, update, and delete metadata associated with objects.  Persisters can also be used to migrate data from one persistence layer to another.  See [Migrate between adapters](https://github.com/samvera/valkyrie/wiki/Migrate-Between-Adapters) for an example pattern.

* ### Query service
  * Query adapters that return Valkyrie resources, found via lookups defined in their persistence module's query service class.  For example, see the [query service class definition for Valkyrie for Postgres](https://github.com/samvera/valkyrie/blob/master/lib/valkyrie/persistence/postgres/query_service.rb#L9) here.

* ### Indexer
  * Metadata adapters that accept Valkyrie resources as query arguments and can index them according to the behavior of a defined persistence type.

## Additional resources

* [Samvera FAQs](https://samvera.org/samvera-community-sourced-software/faq/)
* [Frequently Asked Questions](https://github.com/samvera/valkyrie/wiki/Frequently-Asked-Questions)
* [Applications using Valkyrie](https://github.com/samvera/valkyrie/wiki/Valkyrie-Apps)
