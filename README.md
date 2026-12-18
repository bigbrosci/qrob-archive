# QRob (archived)

> **Development continues in [Q-Robot](https://github.com/bigbrosci/q-robot).**
> Use the [installation instructions](https://github.com/bigbrosci/q-robot/blob/main/install/INSTALL.md)
> and [migration guide](https://github.com/bigbrosci/q-robot/blob/main/docs/migration.md)
> for current commands. Please report issues in the active project.
>
> 本仓库已归档。后续开发和问题反馈请前往 [Q-Robot](https://github.com/bigbrosci/q-robot)。

This repository preserves the earlier implementation for reproducibility.
To keep an existing clone tied to this archive, run the following in that clone.

```bash
git remote set-url origin https://github.com/bigbrosci/qrob-archive.git
```

## Historical overview

QRob (Q-robot) is a toolkit of small command-line helpers for everyday VASP
work: preparing POSCAR, INCAR, KPOINTS and POTCAR inputs, reading OUTCAR and
vasprun.xml results, thermochemistry, and Slurm job checks.

QRob 是一套用于 VASP 日常处理的命令行小工具：准备输入文件、读取计算结果、热化学分析和 Slurm 任务检查。

## Layout

| Folder | What it holds |
| --- | --- |
| `actions_py/` | Python commands ([usage](actions_py/USAGE.md)) |
| `actions_bash/` | Shell and Slurm helpers |
| `brain/` | Shared parsers and parameter data used by the commands |
| `incar_gui/` | A small Flask web page for composing INCAR files ([introduction](incar_gui/INTRODUCTION.md)) |
| `books/` | Reference structures and example calculations |
| `friends/` | Third-party VTST scripts |
| `install/` | Environment file and shell setup snippets |
| `manual/` | Longer and historical documentation |
| `tests/` | Regression tests |

## License

[MIT](LICENSE)
