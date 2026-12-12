## Github Action
```
name: Build CSS Model

on:
  push:
    paths:
      - wiki/model.md

jobs:
  compile:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Generate CSS
        run: |
          mkdir -p generated
          awk -f scripts/wiki.awk \
            wiki/model.md \
            > generated/model.css

      - name: Commit
        run: |
          git config user.name github-actions
          git config user.email github-actions@github.com

          git add generated/model.css

          git diff --cached --quiet || \
          git commit -m "update css model"

          git push
```

## AWK
```
BEGIN {
    section=""
    index=0
}

/^# / {
    section=$0

    sub(/^# /,"",section)

    gsub(/[^A-Za-z0-9_-]/,"-",section)

    index=0

    print ""
    print "." section "::before {"
    print "    content: \"" section "\";"
    print "}"
    print ""

    next
}

/^- / {
    item=$0

    sub(/^- /,"",item)

    index++

    print "." section \
        " li:nth-child(" index ")::before {"

    print "    content: \"" item "\";"

    print "}"

    print ""

    next
}
```