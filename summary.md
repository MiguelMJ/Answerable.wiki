- [Usage](#usage)
- [Options](#options)
- [Description](#description)

## Usage

```bash
python answerable.py summary [--no-ansi] [-l N] [-u ID [-t FILE]]
```

Prints a summary of the answers of the user, along with some statistics.

## Options

| Option                  | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `--no-ansi`             | _Optional_<br />Disable colors.                              |
| `-l N` `--limit N`      | _Optional_<br />Limit the number of items displayed per list. By default is 99. |
| `-u ID` `--user ID`     | _Optional_ *. <br />User ID.                                 |
| `-t FILE` `--tags FILE` | _Optional_ *.<br /> Path of the tags file.                   |

(*) _Required_ if you have not [saved](/MiguelMJ/Answerable/wiki/save) them yet. 

## Description

A summary of the information retrieved from your user is displayed. Mostly, information that you will already find in your own profile, but presented in the console.