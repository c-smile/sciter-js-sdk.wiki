## Execution environment module

The module represents current OS and running environment.

#### constants:

* `env.OS` - OS identification name, for example `"Windows-8.1"`
* `env.PLATFORM` - OS/platform generic name: `"Windows"`, `"OSX"`, `"Linux"`, `"Android"`, etc.
* `env.DEVICE` - device type: `"desktop"`, `"mobile"`

#### functions:

* `env.language()` - returns two-letter language abbreviation of user's default language, for example `"en"` for English.
* `env.country()` - returns two-letter country abbreviation, for example `"CA"` for Canada.  
* `env.userName()` - returns current user name. 
* `env.machineName()` - machine network name.  
* `env.domainName()` - machine network domain.
* `env.launch(path)` - method to open documents and start applications;
    Example: `env.launch("https://sciter.com")` will open default browser with that url.
* `env.variable(name:string[,toset:string | null]): string` - TBD
* `env.variables(): object` - TBD

