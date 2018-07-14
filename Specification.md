Assume this sample `README.md`.

    # Sample

    ## Table of Contents

    ...

    ## Installation

    ### Docker

    ...

    ### Build yourself

    ...

    ## Usage

    ### Launch nukes

    ...

    #### Discard nukes

    ...

## Generating basic ToC

```
md-toc README.md
```

output:

    ## Table of Contents

    1. [Sample](#Sample)
        1. [Table of Contents](#Table-of-Contents)
        1. [Installation](#Installation)
            1. [Docker](#Docker)
            1. [Build yourself](#Build-yourself)
        1. [Usage](#Usage)
            1. [Launch nukes](#Launch-nukes)
                1. [Discard nukes](#Discard-nukes)

## Customizing bullets

```
md-toc README.md --bullet "-" --indent 2
```

output:

    ## Table of Contents

    - [Sample](#Sample)
      - [Table of Contents](#Table-of-Contents)
      - [Installation](#Installation)
        - [Docker](#Docker)
        - [Build yourself](#Build-yourself)
      - [Usage](#Usage)
        - [Launch nukes](#Launch-nukes)
          - [Discard nukes](#Discard-nukes)

- without `indent` option, the indentation will be:
  - if `bullet` is `"1."` -> 4
  - else -> 2
- default: "1." with indent 4

## Limiting the depth of headers

```
md-toc README.md --depth 1
```

output:

    ## Table of Contents

    1. [Sample](#Sample)
        1. [Table of Contents](#Table-of-Contents)
        1. [Installation](#Installation)
        1. [Usage](#Usage)

- default: 0

## Skipping headers

```
md-toc README.md --skip-header 0
```

output:

    ## Table of Contents

    1. [Table of Contents](#Table-of-Contents)
    1. [Installation](#Installation)
        1. [Docker](#Docker)
        1. [Build yourself](#Build-yourself)
    1. [Usage](#Usage)
        1. [Launch nukes](#Launch-nukes)
            1. [Discard nukes](#Discard-nukes)

## Customizing header of ToC

```
md-toc README.md --header "# ToC"
```

output:

    # ToC

    1. [Sample](#Sample)
        1. [Table of Contents](#Table-of-Contents)
        1. [Installation](#Installation)
            1. [Docker](#Docker)
            1. [Build yourself](#Build-yourself)
        1. [Usage](#Usage)
            1. [Launch nukes](#Launch-nukes)
                1. [Discard nukes](#Discard-nukes)

- default: "## Table of Contents"

### Without header

```
md-toc README.md --no-header
```

output:

    1. [Sample](#Sample)
        1. [Table of Contents](#Table-of-Contents)
        1. [Installation](#Installation)
            1. [Docker](#Docker)
            1. [Build yourself](#Build-yourself)
        1. [Usage](#Usage)
            1. [Launch nukes](#Launch-nukes)
                1. [Discard nukes](#Discard-nukes)

## Print the full markdown file

```
md-toc README.md --replace
```

output:

    # Sample

    ## Table of Contents

    1. [Sample](#Sample)
        1. [Table of Contents](#Table-of-Contents)
        1. [Installation](#Installation)
            1. [Docker](#Docker)
            1. [Build yourself](#Build-yourself)
        1. [Usage](#Usage)
            1. [Launch nukes](#Launch-nukes)
                1. [Discard nukes](#Discard-nukes)

    ## Installation

    ...

This command will print full markdown file with replaced ToC.

ToC's will be placed at:

- After the Level 1 Heading
- Before the any other Level 2 Heading
- If there is ToC Section (`## Table of Contents` or desired heading with `--header` option) already, it will be replaced.
- If there is no Level 1 Heading, ToC will be placed at the top of the file.

### Replacing the original file

```
md-toc README.md --replace --inline
```
