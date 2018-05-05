The below options are supported when creating a log object:

| Name                     | Type   | Default              |
|--------------------------|--------|----------------------|
| [ver](#ver-option)       | Number | 1                    |
| [levels](#levels-option) | Object | Default Levels       |
| [level](#level-option)   | string | 'info'               |
| [write](#write-option)   | Object | process.stdout.write |

None of these options are required due to the default values.

## `ver` Option

__Type:__ `Number

__Default:__ 1

__Valid:__ Any number you would like to indicate the log version.

__Description:__

The `ver` option is used to indicate the version of the log format for your own records. If you define a common top level property and in the future change this design, you could increment the version to help you query log data.

It is not a version set by `jrep` apart from the default value. This version number will not change with the releases of new versions of `jrep`.


