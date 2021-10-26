Indexing Team Wiki (Team F) for CSCI4460 Large Scale Programming and Testing (LSPT)

## Team Members and Roles
* **Tabitha Earls**: Project Manager, Developer, Research, Inter-Team Communication Lead
* **Elise Kulka**: Developer, Minute-Keeper
* **Emily Martsolf**: Developer, Code Organization / Quality Assurance
* **Jennifer Zhang**: Developer, GitHub Organizer

## What Does Indexing Do?
* Goal: Make word look-up fast and efficient
  * We store words and their relevant information (i.e., document/location in document, frequency, metadata) to facilitate better searching of queried words
* Main Concept: Inverted Index
  * A data structure with a key and values, where the key is the word, and the value contains all relevant information (mentioned above)

## Success Metrics- External
* Time efficiency
  * Measured in the amount of time it takes for the index to receive a query, process a query, and return the relevant data 
* Freshness of returned information
  * Measured by comparing the date of the returned information with the current date
* Integrity of data
  * Data returned is correct and what was queried, i.e. not the data for a different word in the index, or incorrectly placed information in the index

## Success Metrics- Internal
* Well-documented code
  * Comments are clear and descriptive of each function, other developers will be able to read comments and understand what the code is doing
* Well-organized project structure
  * Files and directories are organized, and GitHub branches are properly managed
* Memory Storage
  * “Good” memory storage: a ratio of memory used to unique information stored
* Memory Management
  * All relevant allocated and deleted files/information have corresponding memory deallocated

## Requirements
* Retrieve metadata from text transformation
* Design a database to store indexing data
* Index documents based on tokens
* Indices are searchable by tokens
* Store document metadata
* Update indices as documents get updated
* Archive irrelevant documents
* Ensure reasonable lookup times
* Send indexing data on request
* Index/store information in different languages
* Allow indexing queries to contain multiple tokens
* Create an admin interface
* Store large amounts of indexing data
* Handle multiple requests at a time
* Handle multiple insertions at a time
* Offensive words are handled appropriately

## Considerations for Scaling Up
  * Issues encountered
  * Millions of queries
  * Index becomes too large to store in memory
  * Inverted lists for specific tokens become very long
  * Various n-grams
  * Various languages
* Storage
  * Insertion/sorting difficult on disk
  * Extract blocks of memory
  * Track modified indexes
  * Merge modified indexes in memory with old data on disk
* Strategies for scaling up
  * Parallelization / Concurrency
  * Distributed processing
  * Compression
  * Skipping
  * Caching common queries
  * Redundancy