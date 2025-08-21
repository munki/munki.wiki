Munki 7, currently in beta, will remove the dependency on Python and will stop including a Python framework.

**Q: What might this mean for [Munki preflight and postflight scripts](Preflight-And-Postflight-Scripts)?**  
A: If your preflight and/or postflight scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

**Q: What might this mean for ["admin-provided conditional item"](Conditional-Items#admin-provided-conditions) scripts?**  
A: Such scripts have always been language-agnostic and can be written in any scripting language, or could be compiled executables. If your scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

**Q: How will this affect [middleware](Middleware)?**  
A: Web request middleware is currently implemented as Python code that is loaded and executed at runtime. Such middleware will need to be rewritten in Swift. A sample middleware project is [here](https://github.com/munki/DemoMiddleware). Several popular middleware modules have been converted to Swift:
  - [AzureStorageMiddleware](https://github.com/munki/AzureStorageMiddleware)
  - [BunnyNetMiddleware](https://github.com/munki/BunnyNetMiddleware)
  - [CloudFrontMiddleware](https://github.com/munki/CloudFrontMiddleware)
  - [GCSMiddleware](https://github.com/munki/GCSMiddleware)
  - [S3Middleware](https://github.com/munki/S3Middleware)

**Q: How will this affect [repo plugins](Repo-Plugins)?**  
A: Repo plugins are Python modules loaded at runtime. They provide a way for Munki admin tools to "talk" to repos other than a standard file-based repo. It's likely that the initial Swift release of Munki will not have support for repo plugins. As this is generally a feature used by/needed by third-party vendors who have integrated Munki into their commercial offerings, it's not a priority for the open-source development of Munki. (and it's technically complex!) If you have ideas and resources (meaning time and effort) to bring repo plugin support to the Swift version of the Munki admin tools, please make yourself known.

**Q: How will this affect [AutoPkg processors](https://github.com/autopkg/autopkg/wiki/Developing-Custom-Processors) that import modules from Munki?**  
A: AutoPkg processor authors should transition away from importing modules from Munki. A common dependency in public recipe repositories is `MunkiLooseVersion`, for which the [`APLooseVersion` class](https://github.com/autopkg/autopkg/blob/7fcfa6d1efd5489436f2794ce02074845b40f365/Code/autopkglib/__init__.py#L896) should be an acceptable drop-in replacement. An example of APLooseVersion usage within a custom processor is [here](https://github.com/autopkg/grahampugh-recipes/blob/2f684bd78167b01ee0d954926e839fe9dc4bfb6d/JamfUploaderProcessors/JamfUploaderLib/JamfPackageRecalculatorBase.py#L92).

More info to come.