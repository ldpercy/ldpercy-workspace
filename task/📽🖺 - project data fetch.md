Project data fetch
==================

Have a standard project data format for ldpercy.github.io to fetch from.

```
2026-10-13		📽🖺	new task
```

### deployments

* [x] 2026-10-31	`html-experiment` 	initial project.js
* [x] 2026-11-19	`html-common`		v0.4.0
* [x] 2026-11-24	`medit`				v0.3.0
* [x] 2026-11-25	`silverdata-js`		v0.0.1
* [x] 2026-12-01	`screensaver`		v0.5.0
* [x] 2026-12-04 	`thought cloud`		v0.0.2
* [x] 2026-12-16	`turtle`			v2.4.0
* [ ] `yearclock`
* [ ] `ldpercy.github.io`




Description
-----------

From: [ldpercy.github.io/[task]/project data fetch](<../../ldpercy.github.io/[task]/project data fetch.md>)

So far the data in ldpercy.github.io is all hardcoded.
Want to try fetching latest updates from each project instead.
Need to add something like this to the root of each project:

`project.json`
```json
{
	"name"			: "",
	"description"	: "",
	"repository"ng replays commit's one at a time, keep this in mind if you find yourself fixing the same conflict over and over again (there are t	: "",
	"version"		: "",
	"commit"		: "",
	"date"			: "",
	"tag"			: ["a","b","c"]
}
```



Standardise meta folders?
-------------------------
Starting to wonder whether the task and wiki folders might be better off combined into a singular `[project]` folder.
Keeping it neat like this though would be need a little adjusting.

Task could still be a subdir, not sure yet about the history.

Also need a subfolder for screenshots/examples.



Screenshots/examples, also schema...
------------------------------------

Okay have gone ahead and combined most of the task and wiki folder into a single 'project' directory.
It's now also holding a 'screenshot' dir.

Did some experiments with tryiong to type json with jsdoc - doesn't work - so I've changed the project json files to become `project.js` modules, with a single default export, and added an initial typedef for it to html-common.


Change HTMLApp to use project-data (and project.css)
----------------------------------------------------
This is the next logical step, undecided if I want to do it now or release what I've got and come back to it.

Also feel like a bit more thought might need to go into it...


Start wrapping this whole thing up
----------------------------------

I've gone through all the projects (that I want displayed on ldpercy.github.io) and made a bunch of updates:
* Added `project.js` data files
* 'task' and 'wiki' dirs combined into 'project' directory - some polish perhaps still needed there
* Added 'project/screenshot' dir so that each project hosts it's own screenshots
* Various little improvements all around (most fairly superficial) while working through it all

At this point I'm really just polishing and tweaking things, and trying to avoid going down further rabbit holes.

So I'm going to cut it off around about here and start pushing things.

Will release new versions of all the projects first


Project releases
----------------

(html-experiment went ages ago)

* First to go will be html-common
* Then all the regular projects, turtle, yearclock etc
* And finally ldpercy.gihub.io



### html-common

Done: [version 0.4.0](<../../html-common/[project]/v0/0.4 - project data.md>)


### Medit, silverdata-js, screensaver

Next to go will be medit, silverdata-js & screensaver - they're lowish priority/risk, not too concerned about bugs in those.


Medit done & released: [0.3 - project data](<../../medit/[project]/v0/0.3 - project data.md>)

silverdata-js - [0.0.1 released](<../../silver-language/silverdata-js/[project]/🎁🐣 - initial work.md>)
NB the deployment path for silverdata-js is actually `silver-language.github.io/silverdata-js/` so will need to work out some things for this path...

Screensaver done & released: [screensaver - project data](<../../screensaver/[project]/v0/v0.5 - project-data.md>)

### thought-cloud

I'm umming and ahhing about thought-cloud - not sure what the future holds for that project as it's really the sort of thing that's been done before & better loads of times.
I'd still like to work on it for fun, but if I do find something out there that really nails the idea then it could get abandoned.

For now though, next to go.
0.0.2 done



Turtle and year-clock
---------------------

These are the important ones, bit more careful for these.


Yearclock done
