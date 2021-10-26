# Architectural Divisions
![Architectural Divisions Diagram](https://drive.google.com/uc?export=view&id=1pGjBzjBiDxIXF3v-NiRIfcwWrgfySjF9)

# API Specifications
![API Specifications Table](https://drive.google.com/uc?export=view&id=1rbyAPqjHix723VwNB-QilP1tgljeC9ie)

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
![Preliminary Design Diagram (Component)](https://drive.google.com/uc?export=view&id=1jNfIN1_jZkDiGCdyKyHc8K__HMejjLk-)

## Indexing
![Preliminary Design Diagram (Indexing)](https://drive.google.com/uc?export=view&id=1OvbvpOfhAA4Zl-ydruyFvlnCwerDmpqO)

### Index Score
For example, calculating the score for this article about cats. We count the number of times “cat” occurs in the article, and give each of those occurrences a weight based on where they appeared. The weights here aren’t set, they’re only for the example. So based on this, “cat” appears in the title once and gets a multiplier of 3.
![Index Score Example](https://drive.google.com/uc?export=view&id=1nULCuXlrzdfmXvInW_Av7EKMeGwWp4X-)