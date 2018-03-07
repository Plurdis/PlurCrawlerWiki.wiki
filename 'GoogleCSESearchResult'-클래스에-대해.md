# 기본 정보
- 위치 : **PlurCrawler.Search.Services.GoogleCSE.GoogleCSESearchResult**
- 상속 받아온 개체 : **ISearchResult** (Interface)

# 멤버목록
### PublishedDate (DateTime?) [속성]
#### 주석
해당 검색 결과가 올라온 날짜를 나타냅니다. null일 수 있습니다.
#### 특성
``` cs
[MySQLType("DATETIME")]
[AccessType("DATETIME")]
```

### OriginalURL (string) [속성]
#### 주석
해당 검색 결과의 원본 URL을 나타냅니다.
#### 특성
``` cs
[MySQLType("VARCHAR(500)")]
[AccessType("LONGTEXT")]
```

### Title (string) [속성]
#### 주석
해당 검색 결과의 제목을 나타냅니다.
#### 특성
``` cs
[MySQLType("VARCHAR(200)")]
[AccessType("LONGTEXT")]
```

### Snippet (string) [속성]
#### 주석
해당 검색 결과를 미리보기 합니다.
#### 특성
``` cs
[MySQLType("LONGTEXT")]
[AccessType("LONGTEXT")]
```

### SimplifySnippet (string) [읽기 전용 속성]
#### 특성
``` cs
[IgnoreProperty]
[JsonIgnore]
```

### Keyword (string) [속성]
#### 주석
검색을 위해 입력했던 키워드를 나타냅니다.
#### 특성
``` cs
[MySQLType("TEXT")]
[AccessType("LONGTEXT")]
```

