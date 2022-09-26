A visual representation of the model is available in the form of an ERD here: 

* [**📄 doc/erd.pdf**](https://github.com/openfoodfoundation/openfoodnetwork/blob/master/doc/erd.pdf)

The data model can also be inspected by viewing the database schema in `db/schema.rb` and the associated `app/models/*` files.

## Generating the ERD
1. Ensure your development environment is [set up](https://github.com/openfoodfoundation/openfoodnetwork/blob/master/GETTING_STARTED.md)
2. Install [pre-requisites](https://voormedia.github.io/rails-erd/install.html).

You can now use this script to re-generate the stored PDF file:

    script/erd


Please commit the latest version, and include in a PR so that it can be kept up to date.

To generate a custom diagram, you can execute the [`rails-erd` gem](https://github.com/voormedia/rails-erd) directly with [custom options](https://voormedia.github.io/rails-erd/customise.html). Eg:
```
rake erd attributes=false filename=~/Desktop/erd-simple
```

    

