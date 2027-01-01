# ha-yaml-kit

Helpers for Home Assistant automation YAML. Templates, checks, less copy-paste.

You already run HA. This is for editing automations in a file instead of clicking around the UI.

## Install

Requires Python 3.9 or newer. Install the CLI from GitHub with pipx:

```bash
pipx install git+https://github.com/kaygaaf/ha-yaml-kit
```

If you already have a checkout, run this from the repo directory:

```bash
pip install .
```

`pip install -e ".[dev]"` also installs pytest, if you want to run the tests.

## Check a file

`automations.yaml` should be a list. Each automation needs an `id`, an `alias`, a trigger, and an action.

```bash
ha-yaml-kit check automations.yaml
```

No output means it looks fine. Problems print to stdout and the command exits 1. That includes invalid dates like `2026-02-30`. If you meant a text ID, quote it: `id: "2026-02-30"`. A missing path exits 2. Pass `-` to read stdin.

```
automations.yaml: item 2: missing alias
automations.yaml: item 3: duplicate id 'porch_on'
```

HA will make up an id and an alias if you leave them out. This check still asks for both. Automations with no name are a pain to find later.

`trigger` or `triggers` both work. Same for `action` and `actions`. One mapping is fine. A list is fine. An empty one (`[]` or `{}`) gets flagged. A blank file still has to be a list. Don't put `trigger` and `triggers` on the same automation.

If you write `actions:` twice in one automation, the second block can replace the first. Put both actions in one list. The checker reports both line numbers for repeated string keys in the same mapping. You can still override defaults inherited through `<<`.

It also warns about two YAML 1.1 things. HA still parses YAML the old way.

- `to: on`, `from: off`, `not_to: off`, `not_from: on`, and `state: on` on a state trigger or condition turn into booleans. Quote them (`"on"`, `"off"`). Quote each state in a list too, as in `to: ["on", "off"]`. The checker tells you which list item needs quotes. It leaves booleans like `state: true` under `variables` alone.
- YAML reads `at: 18:00:00` and `for: 1:00:00` as numbers. Quote each time, even in a list: `at: ["07:00:00", "18:00:00"]`. For time triggers, the checker points out which list items it read as numbers.

If you set `mode`, use `single`, `restart`, `queued`, or `parallel`.

## Templates

These print YAML. Paste the blocks into `automations.yaml`.

The output uses the syntax HA has used since 2024.10: `triggers` and `actions` at the top, `trigger:` and `action:` on each item. Older installs want `platform:` and `service:` there instead.

Motion turns a light on, then off after a few minutes. `mode` is `restart`, so a new trigger starts the timer over.

```bash
ha-yaml-kit template motion-light \
  --motion binary_sensor.hall_motion \
  --light light.hall \
  --minutes 5
```

```yaml
- id: hall_motion
  alias: Hall motion light
  triggers:
    - trigger: state
      entity_id: binary_sensor.hall_motion
      to: "on"
  actions:
    - action: light.turn_on
      target:
        entity_id: light.hall
    - delay:
        minutes: 5
    - action: light.turn_off
      target:
        entity_id: light.hall
  mode: restart
```

Use `--id` and `--alias` if you want your own names. Minutes default to 5.

On at one time, off at another. This prints two automations. Lights, switches, fans, and input_booleans use `domain.turn_on` / `turn_off`. Anything else uses `homeassistant.turn_on` / `turn_off`.

```bash
ha-yaml-kit template schedule \
  --entity switch.porch \
  --on 18:00 \
  --off 23:00
```

```yaml
- id: porch_on
  alias: Porch on
  triggers:
    - trigger: time
      at: "18:00:00"
  actions:
    - action: switch.turn_on
      target:
        entity_id: switch.porch
  mode: single
- id: porch_off
  alias: Porch off
  triggers:
    - trigger: time
      at: "23:00:00"
  actions:
    - action: switch.turn_off
      target:
        entity_id: switch.porch
  mode: single
```

`--id porch_light` writes `porch_light_on` and `porch_light_off`. `--alias "Porch light"` writes "Porch light on" and "Porch light off". Times can be `HH:MM` or `HH:MM:SS`.

`ha-yaml-kit template -h` lists the templates.

## Support

[ko-fi.com/kayorama](https://ko-fi.com/kayorama)
