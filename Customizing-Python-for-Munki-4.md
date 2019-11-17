## Customizing Python for Munki 4

Munki 4 ships with its own Python 3 interpreter, currently based on the Python.org 3.7.4 release, and adding some additional modules to allow calling Apple's Cocoa frameworks. The additional modules are defined in code/tools/py3_requirements.txt in standard `pip` requirements format, and are intended to support Munki's own Python needs.

### Why customize?

You may find you need additional Python modules to be installed -- especially if you use third-party [repo plugins](Repo-Plugins) or [middleware](Middleware).

The maintainers of the Munki project want to be slow, cautious, and conservative about what Python modules are included in the "official" Munki distribution, as it puts them on the hook to keep them updated and to answer support questions for modules they may not even use. It's possible, even likely, over time that additional modules _will_ be added to the set in the "official" Munki distribution, but if you need certain modules, you should not (and do not have to) wait to see if those modules are included by default.

### Building a custom Python framework

You can build a munkitools package yourself containing any modules you want.

You can edit the py3_requirements.txt in code/tools and add your additional modules, then run code/tools/build_python_framework.sh to build that customized framework.

Or you can use https://github.com/gregneagle/relocatable-python directly to build a Python framework containing whatever modules you'd like.

### Custom Python deployment options

#### Building a custom munkitools package

Once you have your custom Python framework, save/copy it to the root of your Munki code repo. You can then run code/tools/make_munki_mpkg.sh to build a munkitools distribution pkg containing your customized Python. See [Building Munki Packages](Building-Munki-packages) for additional information.

#### Separate Python package

Another deployment alternative would be to use the "official" Munki tools releases, but install the tools with the embedded Python deselected, and instead install your custom Python in its place. Building a package of your custom Python is outside the scope of this documentation. You may find some useful pointers [here](Repackaging).