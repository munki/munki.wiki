`supported_architectures` is an optional pkginfo key. Its value is an array of strings. If present, when Munki is considering items for install, it can use this key to find items compatible with the processor architecture of the current machine.

You can specify which architectures a pkg is compatible with:

Intel Only:

```xml
    	<key>supported_architectures</key>
    	<array>
    		<string>x86_64</string>
    	</array>
```

Apple silicon:

```xml
    	<key>supported_architectures</key>
    	<array>
    		<string>arm64</string>
    	</array>
```

Apple silicon and Intel:

```xml
    	<key>supported_architectures</key>
    	<array>
    		<string>arm64</string>
    		<string>x86_64</string>
    	</array>
```

If the key is absent, the item is treated as compatible with all processor architectures.

`supported_architectures` allows the Munki admin to import one item named "Foo", version 1.0 with `supported_architectures` of ["x86_64"], and a another item also named "Foo", version 1.0 with `supported_architectures` of ["arm64"]. Both items are in the repo, both named "Foo", both with the same version number. `managedsoftwareupdate` running on an Intel Mac will find and install the x86_64 "flavor" of Foo-1.0, and `managedsoftwareupdate` running on an Apple silicon Mac will find and install the arm64 "flavor" of Foo-1.0, while using the same manifest:
```xml
<key>managed_installs</key>
<array>
    <string>Foo</string>
</array>
```

### Historical note
This feature has existed in Munki since Macs were using PowerPC processors, and so one used "Power Macintosh" for the PowerPC architecture. Early Intel Macs used 32-bit Intel processors, and the architecture string was "i386". If Apple introduces a new processor architecture in the the future, you can use the value returned by `/usr/bin/arch` to see what string you'd use to match the current architecture.
```bash
bash-3.2$ /usr/bin/arch
arm64
```

