- [Usage](#usage)
- [Options](#options)
- [Description](#description)

## Usage

```bash
python answerable [-v] [--no-ansi] save -u ID [-t SOURCE-FILE]
```

Saves the user information to the `.config` file to be used in future executions.

## Options

| Option                     | Description                                   |
| -------------------------- | --------------------------------------------- |
| `-v`                       | Verbose mode. Logs to stderr.                 |
| `--no-ansi`                | Disable color.                                |
| `-u ID` `--user ID`        | _Required_. <br />User ID.                    |
| `-t FILE` `--tags FILE`    | _Optional_.<br /> Path of the tags file.      |
| `-m MODEL` `--model MODEL` | *Optional*.<br />Recommendation model to use. |

To see more information on the user ID and the tags file, see [where to get the user ID and the tags file](/MiguelMJ/Answerable/wiki/Getting_user_info)

## Description

If you have not saved your user ID and/or tags information before, each Answerable command will need you to introduce it every time. By saving it, the program will detect the `.config` file and read the ID and tags from it.

Keep in mind that the `.config` file is created in the current working directory.

