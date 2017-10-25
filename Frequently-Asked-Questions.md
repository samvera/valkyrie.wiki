# Valkyrie Frequently Asked Questions

## What is Valkyrie?
Valkyrie is a gem which uses the Data Mapper pattern (https://en.wikipedia.org/wiki/Data_mapper_pattern) to abstract out interaction with metadata and file storage backends, restricted to the use cases of a digital repository. The goal is to enable institutions to share front-end or middleware code, but still make a choice that matches their institution’s needs around where to store their metadata and files on the backend.

## How do I use it?
Tutorials can be found here: https://github.com/samvera-labs/valkyrie/wiki 

## Why Valkyrie?

1. Choice

    Valkyrie allows applications to use a variety of different backends for metadata and file storage depending on their institution’s use cases. 

2. Community Inclusion

    Valkyrie enables institutions to share logic independent of where they need to store their metadata or files. This results in more shared code in a wider variety of layers and allows institutions to participate in community development no matter their backend decisions.

3. Simplicity

    Valkyrie resources are populated the same way independent of which backend they are populated from. This means if you persist to multiple backends (Solr & Fedora for instance), you can use the same code to interact with that object no matter where the object comes from. This has the effect of simplifying front-end code which needs to use one over the other.

4. Performance

    While Valkyrie doesn’t inherently provide performance improvements, if performance is necessary an institution can choose an adapter which meets their requirements and migrate to it easily. To enable that decision, benchmarks can be found here: https://github.com/samvera-labs/valkyrie/wiki/Benchmarks 

## What backends are supported?

Valkyrie currently supports storage of metadata in Fedora, Postgres, Solr, and in-memory. It can store files on disk, in Fedora, or in memory. While other adapters aren’t currently planned, Valkyrie provides a number of shared specs (https://github.com/samvera-labs/valkyrie/blob/master/valkyrie/lib/valkyrie/specs/shared_specs.rb) to facilitate easy development of compatible adapters.

## Does Valkyrie have a front-end? Will it replace Hyrax?

No, Valkyrie is a middleware layer (like ActiveFedora) for metadata and file access/storage. Neither have UI components, but applications such as Hyrax can use them and front-end features can be provided there.

## Why is there front-end code and features in the Valkyrie repository?

The Valkyrie repository was built by the Data Mapper Working Group to test whether or not the data mapper pattern could be effectively used to solve a repository’s use cases. To facilitate this, an example application was spun up (what you see at https://github.com/samvera-labs/valkyrie) which has MVP use cases for a “repository.” The gem itself is in a sub-directory (https://github.com/samvera-labs/valkyrie/tree/master/valkyrie), has no UI code, and is what other applications would use.

## Does Valkyrie publish IIIF manifests?
No, IIIF manifests are a front-end concern and Valkyrie doesn’t provide any features related to it. However, applications have used the Valkyrie models and the iiif_manifest gem to generate IIIF manifests.

## Is Valkyrie’s purpose to stop using Fedora?

No, you can use Fedora with Valkyrie.

## Is migrating an ActiveFedora based application worth the effort if I’m going to keep using Fedora?

It may not be worth the time investment to do the upgrade, assuming you’re not already planning on a major change in your infrastructure. However, the Data Mapper Working Group has found a few points about Valkyrie which may influence your decision:

1. Performance with Valkyrie has shown to be better for Fedora, largely because there’s adapters which gets rid of a lot of middleware that ActiveFedora depends on.

2. The consistent interface between multiple backends often leads to a simpler application.

3. If you’re forced to migrate because of other concerns, migrating to Valkyrie may be just as easy as migrating to another version of ActiveFedora, for example.

4. We believe that the data mapper pattern should make migration easier in the future by separating the abstract representation of the models from where it’s persisted.

## Is Hyrax going to use Valkyrie?

Yes! The Hyrax 3.0.0 release, tentatively slated for May 2018, will use Valkyrie as fundamental infrastructure, allowing all Hyrax implementations to reap the benefits of Valkyrie. The work to base Hyrax on Valkyrie will begin on October 9th, and four weeks of work are currently scheduled. More details will be shared on tech calls and community lists as the week progresses, and also will be a common point of discussion at Connect 2017.

## Will Valkyrie support my metadata schema? (RDF?)

Valkyrie Resources have no opinion about RDF predicates and the schema or structure you choose to use. Valkyrie Adapters may allow for a configurable schema which will be applied when it’s saved.

## What kind of data can I store in Valkyrie?
* RDF::URI
* Strings
* Integer
* DateTime
* RDF::Literal
* Valkyrie::ID (Internal identifier)
* Nested objects
* Binaries in StorageAdapters

## Can properties be defined as ordered?
At this time, no. Current work has gone towards supporting features that currently exist in ActiveFedora. Some adapters have ordered properties, but just as a by-product of where the data is stored.

## Does Valkyrie support PCDM?
Valkyrie has no opinion on the schema you use. However, there is support for arbitrarily deep ordered members, which can be persisted as PCDM by an adapter.

## How do I migrate to Valkyrie?
The goal of the Data Mapper Working Group is to provide an answer to this question. Look for a report at Samvera Connect 2017.

## How do I migrate between Valkyrie adapters?
https://github.com/samvera-labs/valkyrie/wiki/Migrate-Between-Adapters 

## Can I use Valkyrie with AWS?
1. S3
    * There is no storage adapter for Amazon S3 yet.
2. EC2
    * Valkyrie should run fine on an EC2 instance.
3. RDS
    * Valkyrie hasn’t been tested with Amazon RDS, but it may work with the Postgres adapter.

## Where can I store files with Valkyrie? Can I store in multiple places?

There are three storage adapters currently: Fedora / On-Disk / In-Memory.

File IDs contain information about which adapter they were generated with, so you can store references to files from different places on a single object (IE, derivatives on disk and original files in Fedora.)
Tutorial: https://github.com/samvera-labs/valkyrie/wiki/Storage-&-Files 

## Can I persist metadata to multiple places at once? (Fedora & Solr or Fedora & Postgres)

Yes.

Valkyrie has a Valkyrie::CompositePersister for making two persisters from two different adapters look like one, but persist to both.

Tutorial: https://github.com/samvera-labs/valkyrie/wiki/Persistence-&-Queries#saving-to-two-backends 

## I’m seeing new patterns in the Valkyrie MVP - what’s with those?

Part of the charge of the Data Mapper Working group was to “Reduce the dependence of Samvera's front-end on inter-community gems, preferring solutions with a larger adoption.” To do so, a number of new patterns were introduced to ensure compatibility and interoperability of these components.

These patterns are largely an exercise of the group, and not necessary to be copied over into every project which uses Valkyrie. They are just an example of how Valkyrie might be used in your Rails application.

## How do I choose which Valkyrie adapter to use?

Any of the adapters will work, and some may be better than others depending on your use cases. The only general guidance and support we can offer come in the form of benchmarks for each of the adapters: https://github.com/samvera-labs/valkyrie/wiki/Benchmarks

## Will using Valkyrie make my application faster?

Valkyrie is not inherently faster. It’s an abstraction layer on different persistence engines, and abstraction layers are slower than just using the tool. However, it gives us the option of choosing a faster backend if performance is the most desired feature.

The goal is to use these shared interfaces to support more institutions with varying use cases. We can have a larger community.

## Does Valkyrie support my digital preservation workflow, including Versioning/Fixity?

Yes.

Files returned from Storage Adapters can have their checksums generated and checked. Details are here: https://github.com/samvera-labs/valkyrie/wiki/Storage-&-Files#calculate-and-verify-checksums 

## Can I store my metadata in X (e.g. MySQL)?

Only Postgres, Fedora, Solr, and in-memory are supported at this time. We have no plans for further adapters to include with the gem, but there are shared specifications to create another one.

If you need advice or support you can create an issue in the Valkyrie repository: https://github.com/samvera-labs/valkyrie/issues 

## Will my application be easier to maintain with Valkyrie?

The Data Mapper Working Group has put a lot of thought and revisions into standard interfaces with shared tests that applications can rely on. We believe those trustworthy interfaces will make for easier maintenance.

## Is Valkyrie sustainable?

This is early days, and one never knows how long a library will last, but:

* Valkyrie provides an interface for applications to build around. There’s a lot of thought towards providing clear, testable interfaces for applications to trust.
* The codebase is relatively small. The gem consists of roughly 4,100 lines of code.
* A set of adapters we expect to be used most often have been embedded in the gem, so that those adapters must work in order for the gem to be released. This way we can ensure the most commonly used adapters remain maintained.

## Who’s using Valkyrie?
* Princeton: https://github.com/pulibrary/figgy/ 
* Hyrax (Soon)