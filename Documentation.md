# Documentation

## Keys
| Key | Description | Example |
|-----|-------------| ------- |
|  -q | XPath query to find data| [Find data](https://github.com/masquel/xmlCat/wiki/Documentation#find-data) |
|  -o | Output filename | [Output file](https://github.com/masquel/xmlCat/wiki/Documentation#output-file) |
|  -r | Replace find data (using together with key `-q`)| [Replace](https://github.com/masquel/xmlCat/wiki/Documentation#replace-data) |
|  -d | Delete found data | [Delete](https://github.com/masquel/xmlCat/wiki/Documentation#delete-file) |


### Find data

    `xmlCat file1.xml -q parent/child[attr=value]`

    `xmlCat file1.xml -q parent/child[attr=value] file2.xml -q parent/child[attr=value2]`

### Output file

    `xmlCat -o out.xml`

    `xmlCat file1.xml -q parent/child[attr=value] file2.xml -q parent/child[attr=value2] -o out.xml`

### Replace data

    `xmlCat file1.xml -q parent/child[attr=value] -r subchild -o out.xml`

### Delete data

    `xmlCat file1.xml -d parent/child[attr=value] -o out.xml`