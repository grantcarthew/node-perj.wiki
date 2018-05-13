## `perj` Options

The following options can be changed when creating a log object. None of these options are required due to the default values:

| Name                  | Type       | Default                         |
|-----------------------|------------|---------------------------------|
| [[levels]]            | Object     | Default Levels (see below)      |
| [[level]]             | String     | 'info'                          |
| [[levelKey]]          | String     | 'level'                         |
| [[levelNumberKey]]    | String     | 'lvl'                           |
| [[dateTimeKey]]       | String     | 'time'                          |
| [[dateTimeFunction]]  | Function   | perj.dateTimeFunctions.epoch    |
| [[messageKey]]        | String     | 'msg'                           | 
| [[dataKey]]           | String     | 'data'                          |
| [[write]]             | Function   | process.stdout.write            |

