## Overview

This action mod allow to enforce timeout for the task that spend estimated amount of time for execution.

## Mod Installation

###### As Internal Framework Dependency

`compile project(":ametiste-routine-mod-task-timeout")`

###### As Application Dependency

`compile "org.ametiste.routine:ametiste-routine-mod-task-timeout:${routineVersion}"`

###### As Runner Mod

`./mod-install -m ametiste-routine-mod-task-timeout -v _VERSION_ -b /opt/routine-runner/bundles`

## Mod Configuration

Next table describes allowed configuration properties and applied effects

| Name   | Type | Default Value | Description |
|------------|-------|---------------|-------------|
|org.ametiste.routine.action.task-timeout.enabled | Boolean | false | Enables task timeout action. |
|org.ametiste.routine.action.task-timeout.defaultTimeout | Integer | 60 | Set default task timeout value in seconds. |

## Meta

repository : [ametiste-routine-mod-task-timeout](https://github.com/ametiste-oss/ametiste-routine-framework/tree/master/ametiste-routine-mod-task-timeout)