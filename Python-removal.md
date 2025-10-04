Munki 7 has removed the dependency on Python and does not include a Python framework.

> [!NOTE]
> The Munki 7 installer does not remove the Munki framework previously installed by Munki 6 and earlier.

#### Q: What might this mean for [Munki preflight and postflight scripts](Preflight-And-Postflight-Scripts)?
**A:** If your preflight and/or postflight scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

#### Q: What might this mean for ["admin-provided conditional item"](Conditional-Items#admin-provided-conditions) scripts?
**A:** Such scripts have always been language-agnostic and can be written in any scripting language, or could be compiled executables. If your scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

#### Q: How will this affect [middleware](Middleware)?
**A:** In Munki 6 and earlier, web request middleware is implemented as Python code that is loaded and executed at runtime. Such middleware will need to be rewritten in Swift. A sample middleware project is [here](https://github.com/munki/DemoMiddleware). Several popular middleware modules have been converted to Swift:
  - [AzureStorageMiddleware](https://github.com/munki/AzureStorageMiddleware)
  - [BunnyNetMiddleware](https://github.com/munki/BunnyNetMiddleware)
  - [CloudFrontMiddleware](https://github.com/munki/CloudFrontMiddleware)
  - [GCSMiddleware](https://github.com/munki/GCSMiddleware)
  - [S3Middleware](https://github.com/munki/S3Middleware)

#### Q: How will this affect [repo plugins](Repo-Plugins)?
**A:** In Munki 6 and earlier, repo plugins are Python modules loaded at runtime. They provide a way for Munki admin tools to "talk" to repos other than a standard file-based repo. For Munki 7, such repo plugins must be rewritten in Swift. A sample repo plugin project is [here](https://github.com/munki/munki/tree/Munki7dev/code/cli/MWA2APIRepo).

#### Q: How will this affect [AutoPkg processors](https://github.com/autopkg/autopkg/wiki/Developing-Custom-Processors) that import modules from Munki?
**A:** AutoPkg processor authors should transition away from importing Python modules from Munki. A common dependency in public recipe repositories is `MunkiLooseVersion`, for which the [`APLooseVersion` class](https://github.com/autopkg/autopkg/blob/7fcfa6d1efd5489436f2794ce02074845b40f365/Code/autopkglib/__init__.py#L896) should be an acceptable drop-in replacement. An example of APLooseVersion usage within a custom processor is [here](https://github.com/autopkg/grahampugh-recipes/blob/2f684bd78167b01ee0d954926e839fe9dc4bfb6d/JamfUploaderProcessors/JamfUploaderLib/JamfPackageRecalculatorBase.py#L92).

#### Q: How will this affect other tools that import modules from Munki?
**A:** Again, developers for tools that integrate with Munki should transition away from importing Python modules from Munki. As a transition aid, the installer package for the initial releases of Munki 7 contains a component package that installs the Python libraries used by Munki 6.7 (aka "munkilib"). This should be considered a temporary accommodation that will be removed in the future.

#### Q: We install Munki 6's Python tools on our Linux-based Munki server so that we can run `makecatalogs` locally. What should we do now that Munki 7 is released?
**A:** You should continue to use Munki 6's `makecatalogs`. In Munki 7, `makecatalogs` is a binary compiled for macOS. It will not run on Linux as-is.

#### Q: If I need Munki 6's Python installed on my managed clients for a limited time while I work to eliminate the dependencies, what can I do?
**A:** See [[Installing Munki 6's Python]].