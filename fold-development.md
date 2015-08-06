
### development notes

* currently developing on Ubuntu 14-04 (x86) 
* using Eclipse 4.4.2

#### generating and running a channel extension plugin

Examine the code for other channel plugins and copy the basic structure.  Use the Eclipse export wizard to export `Deployable plug-ins and fragments` and then generate (or later copy the `.jar` file into) the `~/fold-runtime/extend/plugins` directory.

![Eclipse plugin export dialog](images/fold-extension-plugin-export.png)

#### generating fold-runtime eclipse dir

This is still a nasty, manual process:

* delete the `eclipse` dir from the `fold-runtime` project
* open the `fold.product` file (in project `net.locosoft.fold.packaging`)
* from the Overview tab, start the `Eclipse Product export wizard` and configure as below:

![Eclipse product export dialog](images/fold-product-export.png)
