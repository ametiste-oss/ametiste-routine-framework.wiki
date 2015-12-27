## Overview

This action allow to remove completed tasks automatically to save database performance and disk space.

## Mod Installation

###### As Internal Framework Dependency

`compile project(":ametiste-routine-mod-shredder")`

###### As Application Dependency

`compile "org.ametiste.routine:ametiste-routine-mod-shredder:${routineVersion}"`

###### As Runner Mod

`./mod-install -m ametiste-routine-mod-shredder -v _VERSION_ -b /opt/routine-runner/bundles`

## Mod Configuration

Next table describes allowed configuration properties and applied effects. 

Note, all properties must be start with `org.ametiste.routine.mod.shredder` prefix.

| Name   | Type | Default Value | Description |
|------------|-------|---------------|-------------|
|enabled | Boolean | false | Enables shredding action. |
|shreddingRate | Long | 60000 | Defines fixed rate of shredding task launches in milliseconds. |
|staleStates | String | DONE | Defines list of stale states, on which tasks should be removed. Note, may have value of `DONE` or `TERMINATED`, or bot `DONE,TERMINATED`. |
|staleThreshold.value | Integer | 12 | Defines threshold time value to stale task, TTL of completed task. |
|staleThreshold.unit | String | HOURS | Defines time unit used to resolve `staleThreshold.value`. May have value of `SECONDS`, `MINUTES`, `HOURS`, `DAYS`|

### Configuration Example

Example of `application.yml` that enables shredding for every 10 seconds to remove stale `DONE` and `TERMINATED` tasks, completed 10 and more seconds ago.

```
org:
  ametiste:
    routine:
      mod:
        shredder:
          enabled: true
          shreddingRate: 10000
          staleStates: DONE,TERMINATED
          staleThreshold:
            value: 10
            unit: SECONDS
```

## Mod Components

### Actions

* mod-shredder-shredding-action - _action that schedules stale shredding tasks, executing periodically by fixed rate._

### Task Schemas

* mod-shredder-scheme-shredding-stale-tasks - _scheme to create task that removes another stale tasks. Note, only mod-shredder is allowed to issue tasks of the scheme._

### Tasks Operations

* mod-shredder-op-shredding-stale - _operation to remove stale tasks._

### Reports

* SHREDDING_STALE_REPORT - _simple mod report that contains information about shredding operation execution._     

## Meta

* repository : [ametiste-routine-mod-shredder](https://github.com/ametiste-oss/ametiste-routine-framework/tree/master/ametiste-routine-mod-shredder)
* related issues: [#11](https://github.com/ametiste-oss/ametiste-routine-framework/issues/11)