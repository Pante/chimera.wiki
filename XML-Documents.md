## Contents
<ul>
  <li> <a href = "# Commands Document">Commands Document</a>
  <li> <a href = "# Configuration Document">Configuration Document</a>
  <li> <a href = "# Adding custom tags">Adding custom tags</a>
  <li> <a href = "# Tags summary">Tags summary</a>
</ul>

## Commands Document
A major motivation behind XMC adopting a XML based parsing system is because of XML's structuring. This makes it easy to create and represent tree structures. The `commands.xml` document is XMCs equivalent of the `plugin.yml`'s commands portion. Omission of XML tags will cause XMC to fall back to a safe value specified for the tag.

The following is a basic example of declaring a command with a subcommand that extends `ConfigurableCommand`:
```XML
<?xml version = "1.0" encoding = "UTF-8"?>
<!DOCTYPE commands SYSTEM "commands.dtd">

<commands>
  <command name = "command">
    
    <meta aliases = "cmd, comm" description = "command description" usage = "example usage"/>
    <permission permission = "example.permission" message = "You do not have permission to use this command" allow-console = "true"/>

    <commands>
      <command name = "subcommand">

        <meta aliases = "subcmd, subcomm" description = "command description" usage = "example usage"/>
        <permission permission = "example.permission" message = "You do not have permission to use this command" allow-console = "true"/>

        <configuration>
          <cooldown time = "10"/>
          <worlds type = "whitelist" list = "world1, world2"/>
        </configuration>

      </command>
    </commands>

  </command>
</commands>
```
<a href = "https://github.com/Pante/XMC-Toolkit/blob/master/src/main/resources/example/commands.xml">View Source</a>   |   <a href = "https://github.com/Pante/XMC-Toolkit/blob/master/src/main/resources/dtd/commands.dtd">View DTD</a>

It is compulsory for a `commands.xml` document to include: `<!DOCTYPE commands SYSTEM "commands.dtd">` if using the default <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/Parser">`Parser`</a> obtained from <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/ParserBuilder">`ParserBuilder`</a>.

## Configuration Document
The `configuration.xml` is a XML Document that may be generated alongside `config.yml` in a plug-in's data folder. It is at the user's discretion to decide whether to generate this file. The following is a basic example of configuring a command with a subcommand which extends `ConfigurableCommand`.
```XML
<?xml version = "1.0" encoding = "UTF-8"?>
<!DOCTYPE commands SYSTEM "configuration.dtd">


<commands>
  <command name = "command">

    <commands>
      <command name = "subcommand">

        <configuration>
          <cooldown time = "100"/>
          <worlds type = "whitelist" list = "world1, wordl2"/>
        </configuration>

      </command>
    </commands>

  </command>
</commands>
```

<a href = "https://github.com/Pante/XMC-Toolkit/blob/master/src/main/resources/example/configuration.xml">View Source</a> | <a href = "https://github.com/Pante/XMC-Toolkit/blob/master/src/main/resources/dtd/configuration.dtd">View DTD</a>

It is compulsory for a `configuration.xml` document to include: `<!DOCTYPE commands SYSTEM "configuration.dtd">` if using the default <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/Parser">`Parser`</a> obtained from <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/ParserBuilder">`ParserBuilder`</a>.

## Adding custom tags
XMC uses the <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/Parser">`Parser`</a> class to parse XML Documents. This requires a little knowledge in writing DTD, the benefit of which is the XML document is automatically validated. After which, implement either the <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/nodes/Node">`Node`</a> or <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/xml/tags/Tag">`Tag`</a> interface and register the class to a `Parser`. Node implementations must be self-contained and self-terminating if a loop is used.

## Tags summary

| Tag Name | Attribute Name | Expected Values | Default Value(s) |
| -------- | -------------- | --------------- | ---------------- |
| `command`  | `name` | a name | NIL |
| `meta` | `aliases` | a list of aliases separated by commas | empty list |
| `meta` | `description` | a description | "No description for command" |
| `meta` | `usage` | a usage example | "No usage for command" |
| `permission` | `permission` | the permission | No permission |
| `permission` | `message` | message to display when user does not have permission | "You do not have permission to use this command."
| `permission` | `allow-console` | "True" or "False" | false |
| `cooldown` | `time` | the time in milliseconds | 0 |
| `worlds` | `type` | "whitelist" or "blacklist" | NIL |
| `worlds` | `list` | a list of world names separated by commas | empty list |
