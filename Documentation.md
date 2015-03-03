# Documentation

## Keys

* -q - XPath query to find data

    `xmlCat file1.xml -q parent/child[attr=value]`

    `xmlCat file1.xml -q parent/child[attr=value] file2.xml -q parent/child[attr=value2]`

* -o - output filename

    `xmlCat -o out.xml`

    `xmlCat file1.xml -q parent/child[attr=value] file2.xml -q parent/child[attr=value2] -o out.xml`

* -r - replace found data

    `xmlCat file1.xml -q parent/child[attr=value] -r subchild -o out.xml`

* -d - delete found data by XPath

    `xmlCat file1.xml -d parent/child[attr=value] -o out.xml`