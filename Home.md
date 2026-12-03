# Ikemen GO documentation

This folder documents what Ikemen GO adds to or changes from M.U.G.E.N. For features inherited unchanged from M.U.G.E.N, see the [merged Ikemen GO and M.U.G.E.N documentation](https://potsmugen.github.io/ikemen-merged-docs/).

The same pages are published to the [wiki](https://github.com/ikemen-engine/Ikemen-GO/wiki).

## Getting started

| Page | Contents |
|---|---|
| [Building, Installing and Distributing](Building,-Installing-and-Distributing) | Downloads, building from source, installing M.U.G.E.N content, distributing a game |
| [Updating to 1.0](Updating-to-1.0) | Changes that affect content made for 0.99 |
| [Updating to 1.1](Updating-to-1.1) | Changes that affect content made for 1.0 |
| [Miscellaneous info](Miscellaneous-info) | Common files, game modes, global states, input, netplay, other systems |

## Character and state reference

| Page | Contents |
|---|---|
| [State controllers (new)](State-controllers-(new)) | State controllers that do not exist in M.U.G.E.N |
| [State controllers (changed)](State-controllers-(changed)) | New or changed parameters of M.U.G.E.N state controllers |
| [Triggers (new)](Triggers-(new)) | Triggers and redirections that do not exist in M.U.G.E.N |
| [Triggers (changed)](Triggers-(changed)) | M.U.G.E.N triggers and redirections with new or changed behavior |
| [Character features](Character-features) | New `.def`, `.cns`, `.air` and `.cmd` features |
| [ZSS](ZSS) | Zantei State Script, an alternative syntax for states |

## Stages, motifs and other content

| Page | Contents |
|---|---|
| [Stage features](Stage-features) | New stage `.def` features |
| [Background features](Background-features) | New background elements and BGCtrl controllers |
| [3D model features](3D-Model-features) | glTF models in stages |
| [Screenpack features](Screenpack-features) | New screenpack (`system.def`) features |
| [Lifebar features](Lifebar-features) | New lifebar (`fight.def`) features |
| [Storyboard features](Storyboard-features) | New storyboard features |
| [Lua](Lua) | Lua scripting: arcade paths, external modules, engine functions |

## Contributing to the docs

Documentation changes go in the same pull request as the code change. See [EDITING.md](https://github.com/ikemen-engine/Ikemen-GO/blob/develop/docs/EDITING.md) for the page format and the checks that run on pull requests.
