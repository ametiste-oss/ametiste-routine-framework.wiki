## Overview

This action mod allow to enforce timeout for the task that spend estimated amount of time for execution.

## Mod Installation

`compile "org.ametiste.routine:ametiste-routine-mod-task-timeout:${routineVersion}"`

## Mod Configuration

Next table describes allowed configuration properties and applied effects

| Name   | Type | Default Value | Description |
|------------|-------|---------------|-------------|
|org.ametiste.routine.action.task-timeout.enabled | Boolean | false | Enables task timeout action. |
|org.ametiste.routine.action.task-timeout.defaultTimeout | Integer | 60 | Set default task timeout value in seconds. |

## Meta

repository : [ametiste-routine-mod-task-timeout](https://github.com/ametiste-oss/ametiste-routine-framework/tree/master/ametiste-routine-mod-task-timeout)