# Architectural Divisions

# API Specifications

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

# Preliminary Design (Component)

# Preliminary Design (Index)
## Index Score
For example, calculating the score for this article about cats. We count the number of times “cat” occurs in the article, and give each of those occurrences a weight based on where they appeared. The weights here aren’t set, they’re only for the example. So based on this, “cat” appears in the title once and gets a multiplier of 3.