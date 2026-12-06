# Herdr layouts

Seven layouts for the Herdr app (0.1.7), each a complete folder you can install into an app home: a named layout, its own mod, a theme where it needs one, and a RECIPE.md that explains what you see, how it behaves and what it cannot do yet.

![All seven layouts](contact-sheet.png)

| Layout | In one line |
|---|---|
| [Crew Board](crew-board/) | A heist crew on a cork wall: jobs as blueprints, agents as instant photos, blockers on The Boss's Desk. |
| [Night City](night-city/) | Each space a tower, each tab a floor, each agent a lit window; red windows need you. |
| [Falling Code](falling-code/) | Every agent a column of green code; a call for help freezes into PICK UP. |
| [Queue](queue/) | An urgency ranked agent list beside the live terminals, with blockers always on top. |
| [Noir Office](noir-office/) | Frosted doors, case folders and venetian light; everything grey until someone needs you. |
| [Control Panel](control-panel/) | One strict monospace grid of every agent: state, task, elapsed time and last line. |
| [Fleet Tab](fleet-tab/) | A tab strip and named pane grid with an agent sidebar of cards, Group by and a minimal mode. |

Each folder has `preview.png` and a 12 second `demo.mp4` recorded live in the Herdr app; Fleet Tab adds `preview-minimal.png` and `demo-minimal.mp4` for its minimal sidebar.

## Install

Every layout installs into an app home you choose and never overwrites anything already there. Follow the Install steps in that layout's RECIPE.md: copy its `layouts/`, `themes/` and `mods/` entries only when the destination names are free, then pick the layout in the app.

## About the demo

The previews and videos show a demo scene of ten fake agents in three spaces (api, web, ops): three need you, two are done, one is working, one has exited and the rest are idle. No real work, people or data appear in them.

## Made by

[Vaibhav Rana](https://github.com/vib-z) · [@vib_z on X](https://x.com/vib_z) · [LinkedIn](https://www.linkedin.com/in/vaibhav-rana1)

I'm working toward agents that run an always-on company by themselves, on any machine, acting on live feedback from the real world. Each project below is one piece of that.

## More from the creator

- [faceplate](https://github.com/vib-z/faceplate): live terminal dashboards that you and your agents both read.
- [stampede](https://github.com/vib-z/stampede): send a task from your phone, and a Claude Code lead does it in Herdr on your Mac with other agents. By default nothing is merged, sent or spent until you say yes.
- [tremor](https://github.com/vib-z/tremor): a calmer layout for the Herdr desktop app, with a live map of every agent, readable Claude Code and Codex chat, and usage per machine.
