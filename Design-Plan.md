# Architectural Divisions
![Architectural Divisions Diagram](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/architectural_divisions.png)

# API Specifications
![API Specifications Table](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/api_specs.png)

```
// Returned JSON format getDocs..()

{
    [
        {
            “docID”: “12345”,
            “tokens”: 
                [ 
                    {
                        “token”: “cat”,
                        “positions”: [1, 3, 78, 103],
                    },
                    {
                        “token”: “dog”,
                        “positions”: [5, 8, 45],
                    }
                ]
        }
    ]
}
```


# Preliminary Design 
## Component
![Preliminary Design Diagram (Component)](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/prelim_design_component.png)

## Indexing
![Preliminary Design Diagram (Indexing)](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/prelim_design_indexing.png)

### Index Score
For example, calculating the score for this article about cats. We count the number of times “cat” occurs in the article, and give each of those occurrences a weight based on where they appeared. The weights here aren’t set, they’re only for the example. So based on this, “cat” appears in the title once and gets a multiplier of 3.
![Index Score Example](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/index_score.png)