### Goals

* a minimal set of decisions to create a first bootstrapped nwjs application
* do things lazy means move decision as late as possible e.g. don't download a win version on bootstrapped application creation instead download on distribution creation
* download only for development cycles necessary dependencies
* differentiate between development platform and distribution platform

### Use Cases

<table>
<tr>
<th>Title</th>
<th>Summary</th>
<th>Notes</th>
</tr>
<tr>
<td>application run task</td>
<td>run task that creates the app for the current development platform</td>
<td>should contain watch/hot deployment</td>
</tr>
</table>

### Usage

1. call `yo node-webkit`
2. show defaults for app name, description, example, node-webkit version and guessed platform
3. let user edit defaults or go ahead
4. development
4. a) watch task e.g. `grunt platform_nwjs_version` or `grunt run`, should contain watching for changes
4. b) app creation taks e.g. `grunt platform_nwjs_version` or `grunt app`
5. call `grunt package` create a distribution/package out of it for several platforms, e.g. dmg, msi, exe, deb and rpm supplied as options

### Questions / Suggestions