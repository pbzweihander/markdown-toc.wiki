Assume this sample `README.md` in entire specification pages.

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

## Usage

```bash
Usage: md-toc FILE [options]

Options:
    -h, --help          
    -b, --bullet        
    -t, --indent        
        --max-depth     
        --min-depth     
    -h, --header        
        --no-header 
```

## Generating basic ToC

```bash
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

```bash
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

- default:
  - `bullet`: `"1."`
  - `indent`: `4`
    - if `bullet` is specified but `indent` is not, default `indent` is `2`

## Limiting the depth of headers

```bash
md-toc README.md --min-depth 1 --max-depth 2
```

output:

    ## Table of Contents

    1. [Table of Contents](#Table-of-Contents)
    1. [Installation](#Installation)
        1. [Docker](#Docker)
        1. [Build yourself](#Build-yourself)
    1. [Usage](#Usage)
        1. [Launch nukes](#Launch-nukes)

- default:
  - `min-depth`: `0`
  - `max-depth`: None

## Customizing header of ToC

```bash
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

- default: `"## Table of Contents"`

### Without header

```bash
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

- default: Unset

## Print the full markdown file

```bash
md-toc README.md --inline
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

- ToC's will be placed at:
  - if there is ToC Section (`## Table of Contents` or desired heading with `--header` option) already, it will be replaced.
  - else if there is no Level 1 Heading on top of the file, ToC will be placed at the top of the file.
  - else will be placed between the top Level 1 Heading and the following Level 2 Heading
    - if there is other text in this location, ToC will be located at the end of the text

- default: unset

### Replacing the original file

```bash
md-toc README.md --inline --replace
```

- default: unset
