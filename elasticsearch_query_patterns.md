# Elasticsearch Query Patterns - Complete Guide

## Table of Contents
- [Basic Queries](#basic-queries)
- [Boolean Queries](#boolean-queries)
- [Fuzzy & Text Queries](#fuzzy--text-queries)
- [Filter Queries](#filter-queries)
- [Sorting](#sorting)
- [Aggregations](#aggregations)
- [Array & Multi-field Queries](#array--multi-field-queries)
- [How Each Query Uses the Index](#how-each-query-uses-the-index)

## Basic Queries

### 1. Match All Query
```json
GET /products/_search
{
  "query": {
    "match_all": {}
  }
}

// Uses Index: NO
// Returns all documents without any index lookup
```

### 2. Match Query (Single Field)
```json
GET /products/_search
{
  "query": {
    "match": {
      "title": "matrix"
    }
  }
}

// Uses Index: YES (inverted index)
// Searches for "matrix" in the title field
```

### 3. Match Query with Multiple Terms
```json
GET /products/_search
{
  "query": {
    "match": {
      "description": "action movie"
    }
  }
}

// Uses Index: YES (inverted index)
// Default OR: docs with "action" OR "movie"
// Result: [1,2,5,8,9] (union of both terms)
```

### 4. Match with Operator AND
```json
GET /products/_search
{
  "query": {
    "match": {
      "description": {
        "query": "action movie",
        "operator": "and"
      }
    }
  }
}

// Uses Index: YES (inverted index)  
// Requires both "action" AND "movie"
// Result: [5] (intersection of both terms)
```

## Boolean Queries

### 5. Must (Boolean AND)
```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "matrix" } },
        { "match": { "genre": "sci-fi" } }
      ]
    }
  }
}

// Uses Index: YES (inverted index for both fields)
// Both conditions MUST be true (AND logic)
// Result: Intersection of both queries
```

### 6. Should (Boolean OR)
```json
GET /products/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title": "matrix" } },
        { "match": { "title": "inception" } }
      ],
      "minimum_should_match": 1
    }
  }
}

// Uses Index: YES (inverted index)
// At least one SHOULD match (OR logic)
// Result: Union of both queries
```

### 7. Must NOT (Boolean NOT)
```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "genre": "movie" } }
      ],
      "must_not": [
        { "match": { "rating": "R" } }
      ]
    }
  }
}

// Uses Index: YES (inverted index)
// Must be movie but NOT rated R
// Result: MUST results minus MUST_NOT results
```

### 8. Complex Boolean Combination
```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "type": "movie" } }
      ],
      "should": [
        { "match": { "director": "Nolan" } },
        { "match": { "director": "Wachowski" } }
      ],
      "must_not": [
        { "term": { "status": "discontinued" } }
      ],
      "minimum_should_match": 1
    }
  }
}

// Uses Index: YES (inverted index for all fields)
// Combines AND, OR, and NOT logic
// Result: (MUST AND SHOULD) - MUST_NOT
```

## Fuzzy & Text Queries

### 9. Fuzzy Search (With Edit Distance)
```json
GET /products/_search
{
  "query": {
    "fuzzy": {
      "title": {
        "value": "matix",      // Typo!
        "fuzziness": 1         // Edit distance
      }
    }
  }
}

// Uses Index: YES (inverted index with fuzzy matching)
// Finds terms within 1 edit distance
// Example: "matix" matches "matrix"
```

### 10. Fuzzy with AUTO Fuzziness
```json
GET /products/_search
{
  "query": {
    "match": {
      "title": {
        "query": "matrx",
        "fuzziness": "AUTO"
      }
    }
  }
}

// Uses Index: YES (inverted index with fuzzy matching)
// AUTO fuzziness:
// - 0-2 chars: exact match only
// - 3-5 chars: 1 edit allowed
// - >5 chars: 2 edits allowed
```

### 11. Phrase Query (Exact Order)
```json
GET /products/_search
{
  "query": {
    "match_phrase": {
      "description": "the matrix"
    }
  }
}

// Uses Index: YES (inverted index + position data)
// Requires exact phrase with words in order
// Checks both term existence and positions
```

### 12. Proximity Query (Slop)
```json
GET /products/_search
{
  "query": {
    "match_phrase": {
      "description": {
        "query": "neo matrix",
        "slop": 2          // Allow 2 words between
      }
    }
  }
}

// Uses Index: YES (inverted index + position data)
// Allows up to 2 words between "neo" and "matrix"
// More flexible than exact phrase match
```

## Filter Queries

### 13. Term Filter (No Scoring)
```json
GET /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "category": "electronics" } },
        { "range": { "price": { "lte": 100 } } }
      ]
    }
  }
}

// Uses Index: YES (inverted index + numeric index)
// No scoring calculation = faster performance
// All matching docs get score = 1.0
```

### 14. Exists Filter
```json
GET /products/_search
{
  "query": {
    "bool": {
      "filter": {
        "exists": {
          "field": "discount"
        }
      }
    }
  }
}

// Uses Index: YES (field data/doc values)
// Returns docs where discount field exists (not null)
```

## Sorting

### 15. Sort by Field
```json
GET /products/_search
{
  "query": { "match_all": {} },
  "sort": [
    { "price": { "order": "asc" } }
  ]
}

// Uses Index: YES (DocValues for sorting)
// Column-oriented storage optimized for sorting
// Doesn't need to load full documents
```

### 16. Multi-field Sort
```json
GET /products/_search
{
  "query": { "match_all": {} },
  "sort": [
    { "category": { "order": "asc" } },
    { "price": { "order": "desc" } },
    { "_score": { "order": "desc" } }
  ]
}

// Uses Index: YES (DocValues for all fields)
// Sorts by category, then price, then score
// Efficient multi-level sorting
```

## Aggregations

### 17. Terms Aggregation
```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "categories": {
      "terms": {
        "field": "category.keyword"
      }
    }
  }
}

// Uses Index: YES (DocValues for aggregation)
// Groups documents by category and counts them
// Returns top buckets with counts
```

### 18. Range Aggregation
```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 50 },
          { "from": 50, "to": 100 },
          { "from": 100 }
        ]
      }
    }
  }
}

// Uses Index: YES (numeric index for ranges)
// Creates buckets for price ranges
// Counts documents in each range
```

### 19. Aggregation with Query Filter
```json
GET /products/_search
{
  "query": {
    "match": { "type": "laptop" }
  },
  "aggs": {
    "avg_price": {
      "avg": {
        "field": "price"
      }
    },
    "brand_distribution": {
      "terms": {
        "field": "brand.keyword"
      }
    }
  }
}

// Uses Index: YES (inverted index for query, DocValues for aggs)
// First filters to laptops only
// Then aggregates only on filtered results
```

### 20. Nested Aggregations
```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "categories": {
      "terms": {
        "field": "category.keyword"
      },
      "aggs": {
        "avg_price_per_category": {
          "avg": {
            "field": "price"
          }
        },
        "top_products": {
          "top_hits": {
            "size": 3,
            "sort": [{ "rating": { "order": "desc" } }]
          }
        }
      }
    }
  }
}

// Uses Index: YES (DocValues for all aggregations)
// Groups by category, then calculates metrics per group
// Supports multiple levels of nesting
```

### 21. Filter Aggregation
```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "expensive_products": {
      "filter": {
        "range": { "price": { "gte": 1000 } }
      },
      "aggs": {
        "avg_rating": {
          "avg": { "field": "rating" }
        }
      }
    },
    "cheap_products": {
      "filter": {
        "range": { "price": { "lt": 100 } }
      },
      "aggs": {
        "avg_rating": {
          "avg": { "field": "rating" }
        }
      }
    }
  }
}

// Uses Index: YES (numeric index for filters, DocValues for avg)
// Creates separate filtered buckets for aggregation
```

## Array & Multi-field Queries

### 22. Multi-field Match
```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "matrix",
      "fields": ["title^2", "description", "tags"]
    }
  }
}

// Uses Index: YES (inverted index for all fields)
// Searches multiple fields with optional boosting
// Title matches get 2x score boost
```

### 23. Query on Array Field
```json
// Document structure:
{
  "id": 1,
  "tags": ["action", "sci-fi", "classic"]
}

GET /products/_search
{
  "query": {
    "match": {
      "tags": "action"
    }
  }
}

// Uses Index: YES (inverted index)
// Arrays are flattened and indexed
// Each array element is indexed separately
```

### 24. Terms Query (Multiple Values)
```json
GET /products/_search
{
  "query": {
    "terms": {
      "status": ["available", "preorder"]
    }
  }
}

// Uses Index: YES (inverted index)
// Matches documents with ANY of the provided values
// Acts like an OR query for multiple exact values
```

### 25. Nested Object Query
```json
// Document with nested objects:
{
  "product": "Laptop",
  "reviews": [
    { "user": "Alice", "rating": 5 },
    { "user": "Bob", "rating": 3 }
  ]
}

GET /products/_search
{
  "query": {
    "nested": {
      "path": "reviews",
      "query": {
        "bool": {
          "must": [
            { "match": { "reviews.user": "Alice" } },
            { "range": { "reviews.rating": { "gte": 4 } } }
          ]
        }
      }
    }
  }
}

// Uses Index: YES (nested documents indexed separately)
// Maintains parent-child relationship
// Finds products where Alice gave rating >= 4
```

## Query Types Summary

### Which Queries Use Indexes?

| Query Type | Uses Index? | Type of Index |
|-----------|------------|---------------|
| **match** | YES | Inverted index |
| **term** | YES | Inverted index |
| **range (numeric)** | YES | Numeric index (BKD tree) |
| **range (date)** | YES | Numeric index (as timestamp) |
| **fuzzy** | YES | Inverted index with fuzzy matching |
| **prefix** | YES | Inverted index prefix scan |
| **wildcard** | YES | Inverted index pattern matching |
| **exists** | YES | DocValues or field data |
| **match_all** | NO | Returns all documents |
| **bool** | YES | Combines other queries |

### Scoring vs Filtering

```json
// SCORING QUERY (calculates relevance)
{
  "query": {
    "match": {
      "title": "matrix"
    }
  }
}
// Uses Index: YES
// Calculates relevance score (TF-IDF or BM25)
// Slower due to scoring

// FILTER QUERY (no scoring)
{
  "query": {
    "bool": {
      "filter": {
        "term": {
          "status": "active"
        }
      }
    }
  }
}
// Uses Index: YES
// No relevance calculation
// Faster and cacheable
```

### Query Execution Order Optimization

```json
// Elasticsearch optimizes execution order!
{
  "query": {
    "bool": {
      "must": [
        { "match": { "description": "laptop" } },
        { "term": { "brand": "Apple" } },
        { "range": { "price": { "lte": 2000 } } }
      ]
    }
  }
}

// Uses Index: YES (all three queries use indexes)
// Elasticsearch automatically reorders execution
// Starts with most selective query for efficiency
```

## Performance Tips

### 1. Use Filters When Possible
```json
// Slower (scoring)
{ "query": { "match": { "status": "active" } } }

// Faster (no scoring + cached)
{ "query": { "bool": { "filter": { "term": { "status": "active" } } } } }
```

### 2. Keyword vs Text Fields
```json
// For exact matches, use .keyword
{ "term": { "email.keyword": "user@example.com" } }  // Fast

// Not this
{ "match": { "email": "user@example.com" } }  // Slower (analysis)
```

### 3. Aggregation Performance
```json
// Fast: Use doc_values fields
{ "aggs": { "avg_price": { "avg": { "field": "price" } } } }

// Slow: Text field aggregation (needs fielddata)
{ "aggs": { "terms": { "field": "description" } } }  // Avoid!
```

### 4. Query Result Size
```json
// Limit results when testing
{
  "query": { "match_all": {} },
  "size": 10,  // Don't fetch all docs!
  "track_total_hits": false  // Skip counting if not needed
}
```

## Complex Real-World Example

```json
POST /e-commerce/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "wireless headphones",
            "fields": ["title^3", "description", "tags"],
            "type": "best_fields",
            "fuzziness": "AUTO"
          }
        }
      ],
      "filter": [
        { "term": { "status": "available" } },
        { "range": { "price": { "gte": 50, "lte": 300 } } },
        { "terms": { "brand.keyword": ["Sony", "Bose", "Apple"] } }
      ],
      "should": [
        { "term": { "features": "noise-cancelling" } },
        { "range": { "rating": { "gte": 4.0 } } }
      ],
      "must_not": [
        { "term": { "condition": "refurbished" } }
      ]
    }
  },
  "sort": [
    { "_score": { "order": "desc" } },
    { "rating": { "order": "desc" } },
    { "price": { "order": "asc" } }
  ],
  "aggs": {
    "price_histogram": {
      "histogram": {
        "field": "price",
        "interval": 50
      }
    },
    "top_brands": {
      "terms": {
        "field": "brand.keyword",
        "size": 5
      }
    }
  },
  "size": 20,
  "from": 0
}

// Index Usage Summary:
// - MUST: Uses inverted index with fuzzy matching
// - FILTER: Uses inverted index + numeric index (no scoring)
// - SHOULD: Uses inverted index + numeric index (with boosting)
// - MUST_NOT: Uses inverted index
// - SORT: Uses DocValues for rating and price
// - AGGREGATIONS: Uses DocValues for all metrics
// All parts use indexes for efficiency!
```

## Index Structure Usage Summary

```
Key Points:
1. Almost ALL queries use indexes (except match_all)
2. Different field types use different index structures:
   - Text fields → Inverted index
   - Numeric fields → BKD tree index
   - Boolean fields → DocValues/Bitmap
3. Filters are faster than queries (no scoring)
4. Aggregations and sorting use DocValues (column storage)
5. Fuzzy search uses the same inverted index with special traversal
```

## Summary

- **YES, indexes are used** for almost every query type
- **match_all** is the only query that doesn't use an index
- **Filters** use indexes but skip scoring for better performance
- **Different data types** use optimized index structures
- **Everything is indexed by default** unless you disable it
