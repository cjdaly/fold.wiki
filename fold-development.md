
### development notes

* currently developing on Ubuntu 14-04 (x86-64) 
* using Eclipse 4.4.2

#### generating and hosting a channel extension plugin

Examine the fold source for other channel plugins and copy the basic structure.  Use the Eclipse export wizard to export `Deployable plug-ins and fragments` and then generate (or later copy the `.jar` file into) the `~/fold-runtime/extend/plugins` directory.

![Eclipse plugin export dialog](images/fold-extension-plugin-export.png)

After extension `.jar` files have been generated or copied into  `~/fold-runtime/extend/plugins`, run `./fold.sh extend` to create an Eclipse `bundles.info` file that merges the fold base with the extension plugins.

#### generating the fold-runtime eclipse directory

This is still a nasty, manual process:

* delete the `eclipse` dir from the `fold-runtime` project
* open the `fold.product` file (in project `net.locosoft.fold.packaging`)
* from the Overview tab, start the `Eclipse Product export wizard` and configure as below:

![Eclipse product export dialog](images/fold-product-export.png)
