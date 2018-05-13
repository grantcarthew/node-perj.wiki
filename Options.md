The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                                          | Type       | Default                         |
|-----------------------------------------------|------------|---------------------------------|
| [levels](#levels-option)                      | Object     | Default Levels (see below)      |
| [level](#level-option)                        | String     | 'info'                          |
| [levelKey](#levelkey-option)                  | String     | 'level'                         |
| [levelNumberKey](#levelnumberkey-option)      | String     | 'lvl'                           |
| [dateTimeKey](#datetimekey-option)            | String     | 'time'                          |
| [dateTimeFunction](#datetimefunction-option)  | Function   | perj.dateTimeFunctions.epoch    |
| [messageKey](#messagekey-option)              | String     | 'msg'                           | 
| [dataKey](#datakey-option)                    | String     | 'data'                          |
| [write](#write-option)                        | Function   | process.stdout.write            |

