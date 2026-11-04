> [!NOTE]
> This page describes a new feature in Munki 7.5.

### Introduction

A `deployment` key in a pkginfo file makes that version available to a percentage of your machines. That percentage can grow on a schedule, so a new version doesn't reach every machine at once.

A deployment only decides whether a version is available to a machine, in the same way that `installable_condition` does. If a version's deployment doesn't include a machine, Munki uses the next-highest version available to that machine. Once a version is available, Munki's standard logic applies, the same as for a pkginfo with no `deployment`.

### Details

Add a `deployment` dictionary at the top level of the pkginfo for the new version:

```xml
<key>name</key>
<string>Firefox</string>
<key>version</key>
<string>131.0</string>
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-09T00:00:00Z</date>
    <key>end</key>
    <date>2026-11-21T00:00:00Z</date>
</dict>
```

Rebuild your catalogs with `makecatalogs` after adding or changing a deployment, as you would for any other pkginfo change.

Keep the previous version in your catalogs. It's what machines use until the new version's deployment includes them. If no older version exists, nothing is installed on a machine until the deployment includes it.

#### Which machines a deployment includes

Each machine has a `package_deploy_percent` for each item: a number from 1 to 100, calculated from the machine's serial number and the item's name. Each deployment has a `current_deploy_percent`, which is 0 before `start` and grows according to the schedule.

A deployment includes a machine when the machine's `package_deploy_percent` is less than or equal to the version's `current_deploy_percent`.

- A machine's number stays the same for an item across versions, so the same machines go first for each release of Firefox.
- A machine's number differs from item to item, so the same machines don't go first for everything.

This is evaluated when Munki checks for updates, so a machine picks up a new version on its next check after the deployment includes it. From there, the install follows your normal Munki workflow.

#### Keys

| Key | Type | Description |
|---|---|---|
| `start` | date | When the deployment starts. Required, except with `percent`. |
| `end` | date | When the deployment reaches 100%. |
| `percent_per_hour` | integer, 1-100 | Percent added each weekday hour. |
| `percent_per_day` | integer, 1-100 | Percent added each weekday, spread across its 24 hours. |
| `percent_per_step` | integer, 1-100 | Percent added each step. Requires `step_hours`. |
| `percent` | integer, 1-100 | A fixed percent that you change by hand. |
| `step_hours` | integer, 1 or more | Weekday hours in each step. Use with `end` (optional, default 1) or `percent_per_step` (required). |

A deployment needs exactly one key to set how its percent grows: `end`, `percent_per_hour`, `percent_per_day`, `percent_per_step`, or `percent`. With none of these or more than one, the deployment is invalid and includes no machines.

#### Dates and weekends

- Dates mean local time on each machine, the same as `force_install_after_date`. `2026-11-10T09:00:00Z` means 9:00 AM wherever the machine is.
- Weekends don't count. No step opens on a Saturday or Sunday, so the percent stays at its Friday value until Monday 00:00.
- A `start` on a weekend behaves like the following Monday 00:00.
- An `end` on a weekend behaves like the preceding Saturday 00:00, which is the end of Friday.

### Deployment strategies

These examples use the week of Monday, November 9, 2026. Run `deploymentutil --schedule <name>` to see the exact schedule for any deployment.

#### Over two weeks

Grows about 0.4% each weekday hour, reaching 100% at the end of Friday, November 20. Each weekday adds about 10%. This is a good default for a broad rollout.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-09T00:00:00Z</date>
    <key>end</key>
    <date>2026-11-21T00:00:00Z</date>
</dict>
```

#### Over two weeks, in daily groups

The same dates, with one step per weekday. Each day's machines are included together at midnight, which makes it easier to tie a problem to a group. The percent runs 10, 19, 28, 37, 46, 55, 64, 73, 82, 91, then 100 at the end of Friday, November 20.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-09T00:00:00Z</date>
    <key>end</key>
    <date>2026-11-21T00:00:00Z</date>
    <key>step_hours</key>
    <integer>24</integer>
</dict>
```

#### During one workday

Runs 12, 23, 34, 45, 56, 67, 78, 89, then 100 at 5:00 PM, to keep it within business hours.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-10T09:00:00Z</date>
    <key>end</key>
    <date>2026-11-10T17:00:00Z</date>
</dict>
```

#### Overnight

Grows about 8% an hour from 6:00 PM, reaching 100% at 6:00 AM, before most people start work.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-10T18:00:00Z</date>
    <key>end</key>
    <date>2026-11-11T06:00:00Z</date>
</dict>
```

#### By the hour

Adds 10% each weekday hour: 10% at 9:00 AM, 20% at 10:00 AM, reaching 100% at 6:00 PM. Use a `percent_per_` key when the speed matters more than the finish time.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-10T09:00:00Z</date>
    <key>percent_per_hour</key>
    <integer>10</integer>
</dict>
```

#### By the day

Adds 20% each weekday, spread evenly across its hours: about 0.83% an hour, reaching 100% on Friday, November 13 at 10:00 PM.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-09T00:00:00Z</date>
    <key>percent_per_day</key>
    <integer>20</integer>
</dict>
```

#### In batches

Adds 25% all at once every 24 weekday hours: 25% Monday at 9:00 AM, 50% Tuesday, 75% Wednesday, and 100% Thursday at 9:00 AM.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-09T09:00:00Z</date>
    <key>percent_per_step</key>
    <integer>25</integer>
    <key>step_hours</key>
    <integer>24</integer>
</dict>
```

A week is 120 weekday hours, so a `step_hours` of 120 gives you one batch each Monday.

#### Canary, then raise it by hand

The deployment includes 5% of machines right away, and that doesn't change until you edit the pkginfo. When you're ready, raise `percent`, or replace it with a schedule. Setting `percent` to 100 makes the version available to all machines.

```xml
<key>deployment</key>
<dict>
    <key>percent</key>
    <integer>5</integer>
</dict>
```

#### Canary on a set date

The same, but the deployment includes no machines until Thursday, November 12, then 5%.

```xml
<key>deployment</key>
<dict>
    <key>start</key>
    <date>2026-11-12T00:00:00Z</date>
    <key>percent</key>
    <integer>5</integer>
</dict>
```

### Creating deployments with makepkginfo and munkiimport

Both tools have flags that set each key:

| Flag | Sets |
|---|---|
| `--deployment-start <date>` | `start` |
| `--deployment-end <date>` | `end` |
| `--deployment-percent-per-hour <n>` | `percent_per_hour` |
| `--deployment-percent-per-day <n>` | `percent_per_day` |
| `--deployment-percent-per-step <n>` | `percent_per_step` |
| `--deployment-percent <n>` | `percent` |
| `--deployment-step-hours <n>` | `step_hours` |

Dates use the format `yyyy-mm-ddThh:mm:ssZ`, the same as `--force_install_after_date`. This creates the two-week example above:

```bash
makepkginfo Firefox.dmg --deployment-start 2026-11-09T00:00:00Z --deployment-end 2026-11-21T00:00:00Z
```

These flags only apply when creating a pkginfo. To change an existing deployment, edit the pkginfo.

A `deployment` applies in every catalog its pkginfo is in. A common workflow is to test a new version in a testing catalog with no `deployment`, then add the `deployment` in the same edit that adds the production catalog.

### Watching a deployment

#### deploymentutil

`deploymentutil` is a new, read-only tool that shows every deployment in a repo that hasn't finished:

```
$ deploymentutil
NAME     VERSION  MODE       START             END               STEP    CURRENT  NEXT STEP         STATUS
Firefox  131.0    start/end  2026-11-02 00:00  2026-11-14 00:00  66/241  28       2026-11-04 18:00  in progress
Slack    4.41     static     -                 -                 -       25       -                 static
Zoom     6.2.1    start/end  2026-11-10 09:00  2026-11-10 17:00  -       0        2026-11-10 09:00  scheduled
```

| Option | Effect |
|---|---|
| `--repo-url <url>` | The repo to read, overriding the `repo_url` preference. A repo path argument also works. |
| `--plugin <name>` | The repo plugin to use, overriding the `plugin` preference. |
| `--all` | Also show finished deployments. |
| `--catalog <name>` | Only show pkginfos in this catalog. |
| `--serial <serial>` | Add columns showing where the machine with this serial number falls. This can't see a machine's override. |
| `--schedule <name>` | Print each step's time and percent for an item. |
| `--json` | Print JSON instead of a table. If `deploymentutil` has to mount the repo itself, its mount messages are in the output too, so mount the share first. |

Statuses are `scheduled`, `in progress`, `static` (a `percent` below 100), `complete`, and `invalid`.

`deploymentutil` reads pkginfo files, not catalogs, so it can show changes that clients won't see until you run `makecatalogs`.

#### Logs

A version whose deployment doesn't include the machine is logged at info level. This is normal, so it isn't a warning:

```
Firefox 131.0 not eligible: package_deploy_percent 50 > current_deploy_percent 28 (next step 2026-11-04 18:00)
```

An invalid deployment is logged as an error.

#### ManagedInstallReport.plist

The report's `Deployments` array has an entry for each version checked against a deployment:

| Key | Type | Description |
|---|---|---|
| `name` | string | The item's name. |
| `version` | string | The version with the deployment. |
| `package_deploy_percent` | integer | This machine's number for this item. |
| `current_deploy_percent` | integer | The deployment's percent at the time of the check. |
| `eligible` | boolean | Whether the deployment includes this machine, or `true` when an item that requires this one brought it along. |
| `next_step_date` | date | When the percent next goes up. Absent once at 100, and for a started `percent` deployment. |

A `DeployPercentOverride` key, with `value` and `source`, is present only when an override is in effect.

### Choosing which machines go first or last

#### DeployPercentOverride preference

Setting `DeployPercentOverride` in ManagedInstalls replaces the machine's number for every item, and its `deploy_percent` condition:

```bash
sudo defaults write /Library/Preferences/ManagedInstalls DeployPercentOverride -int 1
```

- A value of 1 puts the machine in the first group of every deployment. This is useful for IT staff and testers.
- A value of 100 puts the machine in the last group of every deployment. This is useful for sensitive machines.

A value outside 1-100 is ignored, with a warning.

#### managedsoftwareupdate --deploy-percent

`--deploy-percent <n>` replaces the machine's number for one run, and takes precedence over the preference. To install everything that's already rolling out:

```bash
sudo managedsoftwareupdate --checkonly --deploy-percent 1
sudo managedsoftwareupdate --installonly
```

Run the install straight after the check. Another check at the machine's normal value would replace what the first check found.

Use `--deploy-percent 100` to skip versions that haven't reached 100%, for that run only.

Neither of these gets a machine into a deployment before its `start`, since the percent is 0 until then.

#### Conditions

A `deploy_percent` fact is available in `conditional_items` and `installable_condition`. It's one number per machine, not calculated per item, so it's the same for every item. You could use it to give the same group of machines something ahead of the rest:

```xml
<key>conditional_items</key>
<array>
    <dict>
        <key>condition</key>
        <string>deploy_percent &lt;= 10</string>
        <key>managed_installs</key>
        <array>
            <string>BetaTools</string>
        </array>
    </dict>
</array>
```

See [[Conditional Items]] for more on conditions.

### Changing or pausing a deployment

Edit the pkginfo and run `makecatalogs`. Clients use the new values at their next check.

- To pause, move `start` later, or lower `percent`. A deployment includes no machines before `start`, even with an override, though a machine can still get the item through a gated item that requires it.
- A deployment doesn't remove anything. A machine that already installed a version keeps it, even if the deployment no longer includes it. Munki's normal checks decide what happens next: a newer version at the same path is seen as already installed, so nothing changes, while versions at different paths are independent installs.

### How deployments work with other Munki features

- **Other conditions:** A version must pass `minimum_munki_version`, `minimum_os_version`, `maximum_os_version`, `supported_architectures`, and `installable_condition` before its deployment is checked. If any of them fails, Munki moves on to the next-highest version.
- **Optional installs:** Managed Software Center only offers versions available to the machine. An item with no available version doesn't appear until its deployment includes the machine, and users can't get a version early.
- **`requires`:** As a best practice, set a `deployment` on the main item and no `deployment` on the items it requires. Those items install with the main item, and anything else that needs them gets them right away. Each item follows its own deployment, and a version the machine can use always comes first. If a required item has no available version only because its deployment doesn't include the machine:
  - An item whose own `deployment` includes the machine brings the required item's highest version with it, whatever that item's schedule says, including before its `start` or while it's paused. The same applies down the chain. The report shows `eligible: true` for the required item, and `deploymentutil --serial` still shows `no` under `ELIGIBLE` for it.
  - An item with no `deployment` gets a warning and a `Can't install` problem item, the same as for a failed `installable_condition`, and users see it under Problem updates in Managed Software Center. It installs once the requirement is available.
  - An invalid deployment is never brought along, and neither is a version that also failed another check.
- **`update_for`:** Each item follows its own deployment, and is never brought along.
- **`managed_uninstalls`:** Removals aren't affected by deployments.
- **`autoremove`:** Not affected by deployments.
- **[[Force Install After Date]]:** Only applies once that version's deployment includes the machine. If the date has already passed by then, the install is forced right away.
- **`repoclean`:** Always keeps versions with an unfinished or invalid deployment, without counting them toward `--keep`. A finished deployment counts as a normal version a day after it finishes.

### Older Munki clients

Clients older than Munki 7.5 ignore the `deployment` key, so they see the new version right away.

To keep older clients on the previous version, also set `minimum_munki_version` to `7.5` on the new version. Those clients then won't get the new version until they've updated Munki.

### Invalid deployments

An invalid deployment fails closed: it includes no machines, and clients log an error. `makecatalogs` prints a warning but still builds the catalogs, and `deploymentutil` shows the reason. The catalog rebuilds in `munkiimport` and `repoclean` only print errors, so they don't show this warning. `makepkginfo` and `munkiimport` won't create an invalid deployment.

A deployment is invalid if it has:

- More than one of `end`, `percent_per_hour`, `percent_per_day`, `percent_per_step`, and `percent`, or none of them
- No `start`, except with `percent`
- An `end` at or before `start`, including a schedule with no weekday time between them, such as a start on Saturday and an end on Sunday
- A date that isn't a `<date>`
- A percent or rate that isn't an `<integer>` from 1 to 100
- A `step_hours` that isn't an `<integer>` of 1 or more
- A `step_hours` with `percent_per_hour` or `percent_per_day`
- A `percent_per_step` without `step_hours`

`makecatalogs` also warns about two valid configurations that are probably mistakes: a `start` or `end` on a weekend (except an `end` of exactly Saturday 00:00), and a `step_hours` with `percent`, which clients ignore.
