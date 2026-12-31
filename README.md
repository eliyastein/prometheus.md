<p align="center">
  <img src="assets/sacred-chao.svg" width="144" alt="Sacred Chao with a pentagon and golden apple">
</p>

<h1 align="center">PROMETHEUS.md</h1>

<p align="center"><strong>Eight ways to look at the same thing.</strong></p>

Prometheus is a [one-file skill][skill] for AI agents. It turns Timothy Leary's
[eight circuits of consciousness][circuits], in Robert Anton Wilson's expanded telling,
into eight questions an agent can ask while it works.
A circuit is a metaphor for a way of paying attention. The experiment here is whether
changing the question changes the answer. You can try it without taking a position on
machine consciousness.

# Example

Say you want a closing announcement for a museum. It's 5:50. The doors shut at six.

```text
  1   2   3   4   5   6   7   8
 [x] [ ] [x] [ ] [ ] [ ] [ ] [ ]    "We close at six. You have ten minutes
                                      to find your coat and meet your friends."

 [ ] [ ] [ ] [ ] [x] [ ] [ ] [x]    "At six, the portraits get the place
                                      to themselves."
```

The first thinks about what a visitor needs to know. The second listens to the room
and gives the paintings a life after hours. Flip all four and you might get this.

> Ten minutes until closing. Gather your coats and friends. At six, the portraits
> get the place to themselves.

## Try it

Give your agent [SKILL.md][skill] and try this prompt.

> Use Prometheus. Activate circuits 5 and 8. Write one line for a museum at closing time.

Or try a bigger question.

> Read SKILL.md and activate the 8th circuit and tell me the meaning of life

## Install the plugin

Codex and Claude Code use the same [marketplace](.claude-plugin/marketplace.json).
Pi reads [package.json](package.json). All three load the same [skill][skill].
If you already installed a standalone copy, remove it first to avoid duplicate entries.

### [Codex CLI][codex]

```sh
codex plugin marketplace add eliyastein/prometheus.md
codex plugin add prometheus@prometheus-md
```

Start a new session and look for `prometheus:prometheus` in `/skills`.

### [Claude Code][claude]

```sh
claude plugin install prometheus --marketplace eliyastein/prometheus.md
```

Start a new session and type `/prometheus` to find the skill in the command menu.

Inside Claude Code you can also run
`/plugin install prometheus --marketplace eliyastein/prometheus.md`.

If your version has no `--marketplace` flag, use two steps.

```text
/plugin marketplace add eliyastein/prometheus.md
/plugin install prometheus@prometheus-md
```

### [Pi][pi]

```sh
pi install git:github.com/eliyastein/prometheus.md
```

Start a new session and type `/skill:prometheus`.

To try it once without installing, run
`pi --skill plugins/prometheus/skills/prometheus` from the root of this checkout.

For a local install, run the shell commands from the root of this checkout
and replace `eliyastein/prometheus.md` with `"$PWD"`. In Pi, replace the
whole `git:` source with `"$PWD"`.

## Pick your circuits

The first `prometheus` names the plugin and the second names the skill. Use
`$prometheus:prometheus` in Codex, `/prometheus:prometheus` in Claude Code
or `/skill:prometheus` in Pi.

```text
$prometheus:prometheus 3 Give me a testable definition of "ready to ship".
/prometheus:prometheus 2+4+7 Why do we agree in meetings and object in private?
$prometheus:prometheus survival + semantic Rewrite this warning about deleting an album.
/prometheus:prometheus all Design a library for people who work nights.
$prometheus:prometheus auto This story dies halfway through. Help me find out why.
```

Pick any combination by name or number. Your picks apply to the current task.
With `auto` or no picks, the agent chooses the smallest useful set.
Ask "Which circuits did you use and what changed?" if you're curious.

## The eight switches

| # | Circuit | What it notices |
| --- | --- | --- |
| 1 | Oral Bio-Survival | What feels threatened and what would make it safe |
| 2 | Anal Emotional-Territorial | Who gets to decide and who can push back |
| 3 | Time-Binding Semantic | Which words, symbols or measurements carry the idea |
| 4 | "Moral" Socio-Sexual | The unwritten rules of belonging, care and consent |
| 5 | Holistic Neurosomatic | How a moment feels in the body |
| 6 | Collective Neurogenetic | Patterns and stories handed down across generations |
| 7 | Meta-Programming | The assumption that shaped the question |
| 8 | Non-Local Quantum | Connections that appear when you redraw the boundaries |

## Where this comes from

**Robert Anton Wilson, *Prometheus Rising*** (1983, revised 1997, New Falcon).
The expanded eight-circuit version used here.

**Joanna and Timothy Leary, *Neurologic*** (1973). The seven-circuit first draft.

**[xraymemory/shrooms.md](https://github.com/xraymemory/shrooms.md)** inspired the
idea of giving an agent a little field manual for changing its state of mind.

## License

[MIT](LICENSE)

The [Sacred Chao][chao] header image by Trent Buck, modified by AnonMoos, is in the public domain.

[chao]: https://commons.wikimedia.org/wiki/File:Sacred-Chao.svg
[circuits]: https://en.wikipedia.org/wiki/Eight-circuit_model_of_consciousness
[skill]: plugins/prometheus/skills/prometheus/SKILL.md
[codex]: https://developers.openai.com/codex/plugins/build/
[claude]: https://code.claude.com/docs/en/plugin-marketplaces
[pi]: https://pi.dev/packages
