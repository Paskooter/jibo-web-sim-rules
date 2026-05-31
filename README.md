# jibo-web-sim-rules

Companion launch-rule pack for **jibo-web-sim**.

The simulator ships no skill content. A stock `jibo-be` bundle only carries
`launch.rule` files for `chitchat`, `idle`, and `nimbus` — every other
voice-launchable skill (clock, settings, gallery, etc.) is routed by the
cloud's intent router in normal use.

This pack supplies on-device launch rules for those skills so they can run
offline against the simulator. It also bundles the `yes_no` factory grammar
that every MIM yes/no prompt expands `$factory:yes_no` against.

## Contents

```
node_modules/@be/
  circuit-saver/launch.rule
  clock/launch.rule
  create/launch.rule
  friendly-tips/launch.rule
  gallery/launch.rule
  greetings/launch.rule
  ifttt/launch.rule
  main-menu/launch.rule
  settings/launch.rule
  who-am-i/launch.rule
factory_rules/
  yes_no.grm
```

## Use

Unpack this somewhere, then start the simulator with `EXTERNAL_RULES`
pointing at it:

```sh
EXTERNAL_RULES=/path/to/jibo-web-sim-rules \
EXTERNAL_SKILLS=/path/to/your/skill-bundles \
node server.js
```

The simulator mounts the pack at `/external-rules` and walks it for
`launch.rule` and `*.grm` files alongside the skill bundle's own tree.
With both available, the rule registry covers ~14 skills + the yes_no
factory.

## License

These files mirror the structure jibo-nlu's compiler accepts. Each is a
text grammar file under `.rule` / `.grm` DSL — no executable code.
