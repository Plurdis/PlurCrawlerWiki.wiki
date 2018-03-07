# Base Information
- Location : **PlurCrawler.Search.Services.GoogleCSE.GoogleCSESearchResult**
- Inherit From : **ISearchResult** (Interface)

# Members
### PublishedDate (DateTime?) [Property]
#### Remark
Indicates the date the search results were uploaded. It can be null.
#### Attributes
``` cs
[MySQLType("DATETIME")]
[AccessType("DATETIME")]
```

### OriginalURL (string) [Property]
#### Remark
Indicates the original URL of the search result.
#### Attributes
``` cs
[MySQLType("VARCHAR(500)")]
[AccessType("LONGTEXT")]
```

### Title (string) [Property]
#### Remark
Indicates the Title of the search result.
#### Attributes
``` cs
[MySQLType("VARCHAR(200)")]
[AccessType("LONGTEXT")]
```

### Snippet (string) [Property]
#### Remark
Show preview of the search result.
#### Attributes
``` cs
[MySQLType("LONGTEXT")]
[AccessType("LONGTEXT")]
```

### SimplifySnippet (string) [ReadOnly Property]
#### Attributes
``` cs
[IgnoreProperty]
[JsonIgnore]
```

### Keyword (string) [Property]
#### Remark
Indicates Keyword for search.
#### Attributes
``` cs
[MySQLType("TEXT")]
[AccessType("LONGTEXT")]
```

