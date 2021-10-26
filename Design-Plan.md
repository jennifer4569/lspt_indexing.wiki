# Architectural Divisions
![Architectural Divisions Diagram](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/Architectural%20Divisions%20Diagram.png)

# API Specifications
![API Specifications Table](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/API%20Specifications%20Table.png)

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
![Preliminary Design Diagram (Component)](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/Preliminary%20Design%20Diagram%20(Component).png)

## Indexing
![Preliminary Design Diagram (Indexing)](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/Preliminary%20Design%20Diagram%20(Indexing).png)

### Index Score
For example, calculating the score for this article about cats. We count the number of times “cat” occurs in the article, and give each of those occurrences a weight based on where they appeared. The weights here aren’t set, they’re only for the example. So based on this, “cat” appears in the title once and gets a multiplier of 3.
![Index Score Example](https://github.com/jennifer4569/lspt_indexing/blob/main/wiki/images/design_plan/Index%20Score%20Example.png)