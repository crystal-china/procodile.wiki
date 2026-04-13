# Runtime Issues

Procodile tracks important runtime problems and keeps them visible until they are resolved.

These issues are shown in the terminal after CLI commands finish, so you can immediately see which problems need attention and should be fixed as soon as possible.

They are also shown in `procodile status` output.

The current Crystal implementation defines exactly four runtime issue types:

* `ProcessFailedPermanently`
* `ScheduledRunFailed`
* `InvalidSchedule`
* `ScheduledRunSkippedRepeatedly`

In practice, a wider range of concrete failures are grouped into those four types, including the following cases:

* a normal process failed to start
* a normal process failed repeatedly and will no longer be respawned automatically
* a normal process stopped while automatic respawning is disabled
* a scheduled process failed to start
* a scheduled process failed with a non-zero exit status
* a scheduled process has an invalid cron expression
* a scheduled process repeatedly skipped runs because a previous run was still active
* a missing `--env-file`, an invalid env file format, or duplicate env keys caused a process to fail to start
* If a normal process exits successfully but does not behave like a daemon, Procodile also adds a hint indicating that it may not be suitable as a long-running Procfile process.

## What Is Not a Runtime Issue

If a process has been removed from the `Procfile` but is still running, that is not a runtime issue. Procodile reports it as a supervisor message or status condition instead.

## Clearing Runtime Issues

Runtime issues are cleared automatically when the problem is resolved.

Typical ways runtime issues are cleared include:

* a failed normal process starts successfully again
* a scheduled process later runs successfully
* an invalid schedule is fixed and then `reload` or `restart -p job` is run
* a repeatedly skipped scheduled job later gets a successful run window again

In the typical case, runtime issues do not prevent the supervisor from starting or continuing to run. 

Once the problem is fixed, you usually only need to restart the affected app, or reload in cases such as a fixed invalid schedule.

For example, if `--env-file` resolves to `.env` and no `.env` file exists in your application root, running the following command will produce a runtime issue:

```bash
$ bin/procodile start --proxy --env-file
Started Procodile supervisor with PID 1488823
Active issues:
 - Process 'app1' failed to start: The file .env could not be found. Fix it, then run `procodile restart -p app1`.
```

You can then create `.env` and run `procodile restart -p app1` to fix it. You do not need to pass `--proxy` or `--env-file` again, because the runtime issue did not prevent the supervisor itself from starting successfully with those startup options.

# Errors

Some failures are not tracked as runtime issues at all. Instead, Procodile raises an immediate error and the command fails at once. Unlike runtime issues, direct errors stop the current command immediately.

This usually happens when Procodile cannot safely continue, for example:

* the `Procfile` is missing or empty
* process names are invalid or duplicated
* an options file references an unknown process
* CLI usage is invalid, or a command is used with incompatible options
* the supervisor is not running for a command that requires it
* a command asks to start or restart a process that no longer exists in the current configuration
* a command asks to stop a process that has no matching running instances
* the PID directory is not clean when starting a supervisor
* daemonization fails while starting the supervisor in the background
* immediate process setup fails, for example because a port cannot be allocated or `network_protocol` is invalid
* the control server disconnects or returns an explicit error

Typical direct error messages include:

* `Procfile not found at ...`
* `Unknown process 'app1'. A typo?`
* `Process 'app1' has been removed from the Procfile and cannot be started or restarted. Run `procodile stop -p app1` to stop it.`
* `Procodile supervisor isn't running`
* `Control server disconnected. Check procodile.log for details.`
