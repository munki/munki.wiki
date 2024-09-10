A future Munki release (current target: version 7.0) will remove the dependency on Python and will stop including a Python framework.

**Q: What might this mean for [Munki preflight and postflight scripts](Preflight-And-Postflight-Scripts)?**  
A: If your preflight and/or postflight scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

**Q: What might this mean for ["admin-provided conditional item"](Conditional-Items#admin-provided-conditions) scripts?**  
A: Such scripts have always been language-agnostic and can be written in any scripting language, or could be compiled executables. If your scripts rely on Munki's included Python (/usr/local/munki/munki-python or /usr/local/munki/Python.framework), you should transition to using a Python install managed separately. ([MacAdmins Python](https://github.com/macadmins/python) might be a good choice.)

**Q: How will this affect [middleware](Middleware)?**  
A: Web request middleware is currently implemented as Python code that is loaded and executed at runtime. The current plan is to provide an adapter that converts such middleware modules into standalone Python scripts (again, you may need to provide your own Python). The plan is to also support compiled middleware: that is, middleware implemented as compiled executables.

**Q: How will this affect [repo plugins](Repo-Plugins)?**  
A: Repo plugins are Python modules loaded at runtime. They provide a way for Munki admin tools to "talk" to repos other than a standard file-based repo. It's likely that the initial Swift release of Munki will not have support for repo plugins. As this is generally a feature used by/needed by third-party vendors who have integrated Munki into their commercial offerings, it's not a priority for the open-source development of Munki. (and it's technically complex!) If you have ideas and resources (meaning time and effort) to bring repo plugin support to the Swift version of the Munki admin tools, please make yourself known.

More info to come.