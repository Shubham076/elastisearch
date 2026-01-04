# Elasticsearch/Lucene Index Read & Write Paths

## Table of Contents
- [Write Path](#write-path)
- [Index Files Structure](#index-files-structure)
- [Read Path](#read-path)
- [Segment Management](#segment-management)
- [Memory vs Disk](#memory-vs-disk)
- [Query Patterns Guide](elasticsearch_query_patterns.md) - Comprehensive examples of all query types

## Write Path

### 1. Document Ingestion Flow
```
Document → Analysis → Buffer → Segment → Commit
```

### Detailed Write Process

#### Step 1: Document Reception
```json
POST /products/_doc
{
  "name": "Matrix DVD",
  "description": "A hacker discovers reality is a simulation",
  "price": 19.99,
  "tags": ["sci-fi", "action"]
}
```

#### Step 2: Text Analysis Pipeline
```
Input: "A hacker discovers reality is a simulation"
         ↓
Tokenization: ["A", "hacker", "discovers", "reality", "is", "a", "simulation"]
         ↓
Lowercase: ["a", "hacker", "discovers", "reality", "is", "a", "simulation"]
         ↓
Stop Words Removal: ["hacker", "discovers", "reality", "simulation"]
         ↓
Stemming: ["hack", "discov", "real", "simul"]
```

#### Step 3: In-Memory Buffering
```
Memory Buffer (IndexWriter):
├── Terms Dictionary (HashMap)
│   ├── "hack" → [DocID: 1, Position: 10]
│   ├── "discov" → [DocID: 1, Position: 11]
│   ├── "real" → [DocID: 1, Position: 12]
│   └── "simul" → [DocID: 1, Position: 15]
├── Document Store
│   └── Doc1: Original JSON
└── Buffer Size: 512KB / 10MB (configured limit)
```

#### Step 4: Segment Creation (Flush)
Triggers:
- Buffer full (RAM limit reached)
- Refresh interval (default 1 second)
- Manual flush command

```
Buffer → Segment_0 (Immutable files on disk):
├── segment_0.tip  (Terms Index)
├── segment_0.tim  (Terms Dictionary)
├── segment_0.doc  (Document/Posting Lists)
├── segment_0.pos  (Positions)
├── segment_0.pay  (Payloads)
├── segment_0.nvd  (Norms)
├── segment_0.nvm  (Norm metadata)
├── segment_0.dvd  (DocValues data)
├── segment_0.dvm  (DocValues metadata)
├── segment_0.tvd  (Term vectors)
├── segment_0.fdt  (Stored fields data)
├── segment_0.fdx  (Stored fields index)
└── segment_0.si   (Segment info)
```

#### Step 5: Commit
```
segments_N file (commit point):
{
  "generation": 5,
  "segments": ["segment_0", "segment_1", "segment_2"]
}
```

## Index Files Structure

### Field Indexing Control - Not Everything is Indexed!

#### Mapping Configuration Per Field
```json
PUT /my_index
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "index": true         // Searchable (default)
      },
      "description": {
        "type": "text",
        "index": false        // NOT searchable, only stored
      },
      "price": {
        "type": "float",
        "index": true,        // Searchable
        "doc_values": true    // For sorting/aggregations
      },
      "internal_notes": {
        "type": "text",
        "index": false,       // Not searchable
        "store": false,       // Not even stored!
        "doc_values": false   // Not for aggregations
      },
      "metadata": {
        "type": "object",
        "enabled": false      // Completely ignored, stored as-is
      }
    }
  }
}
```

#### Index Options Explained

| Setting | What it Controls | Storage Impact | Use Case |
|---------|-----------------|----------------|----------|
| `"index": true` | Field is searchable | Creates inverted index/BKD tree | Normal searchable fields |
| `"index": false` | Field NOT searchable | No index created, saves space | Display-only fields |
| `"store": true` | Store separately in .fdt | Duplicates data | Retrieve without _source |
| `"store": false` | Only in _source | No duplication | Default, saves space |
| `"doc_values": true` | Column storage | Creates .dvd files | Sorting, aggregations |
| `"doc_values": false` | No column storage | Saves significant space | Text fields default |
| `"enabled": false` | Not parsed at all | Stored as-is in _source | Pass-through data |

#### What Gets Indexed by Default?

```json
Document:
{
  "title": "Matrix",           // Indexed (text)
  "year": 1999,                // Indexed (numeric)
  "rating": 8.7,               // Indexed (numeric)
  "available": true,           // Indexed (boolean)
  "description": "Long text",  // Indexed (text)
  "internal_id": "ABC123"      // Indexed (keyword)
}

Default behavior:
- Text fields → Indexed + Analyzed
- Numbers → Indexed (BKD tree) + DocValues
- Booleans → DocValues (maybe indexed)
- Keywords → Indexed + DocValues
- Objects → Each property indexed recursively
```

#### Storage Impact Examples

```
1M Documents with Different Index Settings:

Field: "description" (average 1KB text)

Option 1: Fully indexed (default)
{
  "type": "text",
  "index": true
}
Storage: 150MB (inverted index) + 1GB (_source)
Can: Search, highlight, retrieve

Option 2: Not indexed, but stored
{
  "type": "text",
  "index": false
}
Storage: 0MB (no index) + 1GB (_source)
Can: Retrieve only, NOT searchable

Option 3: Indexed but not stored separately
{
  "type": "text",
  "index": true,
  "store": false  // default
}
Storage: 150MB (inverted index) + 1GB (_source)
Can: Search and retrieve from _source

Option 4: Completely disabled
{
  "enabled": false
}
Storage: 1GB (_source only, treated as binary blob)
Can: Retrieve as-is, no parsing/searching
```

#### Common Patterns

```json
// Search-only field (don't need original)
{
  "search_text": {
    "type": "text",
    "index": true,
    "store": false  // Use _source
  }
}

// Display-only field (never search)
{
  "thumbnail_url": {
    "type": "keyword",
    "index": false,
    "doc_values": false
  }
}

// Metrics field (aggregate but don't search)
{
  "response_time_ms": {
    "type": "float",
    "index": false,      // Don't need range queries
    "doc_values": true   // Need aggregations
  }
}

// Large text for retrieval only
{
  "pdf_content": {
    "type": "text",
    "index": false,      // Too large to index
    "store": true        // Store compressed separately
  }
}
```

#### What Happens When Field Not Indexed?

```
Query on non-indexed field:
GET /products/_search
{
  "query": {
    "match": {
      "internal_notes": "important"  // index: false
    }
  }
}

Error Response:
{
  "error": {
    "type": "search_phase_execution_exception",
    "reason": "Cannot search on field [internal_notes] since it is not indexed."
  }
}

But you CAN still:
- Retrieve it in _source
- Use it in scripts (slowly)
- Return it in search results
```

#### Dynamic Mapping - What Happens to New Fields?

```json
// If you index a document without defining mapping:
POST /my_index/_doc/1
{
  "name": "John",          // New field!
  "age": 30,               // New field!
  "email": "john@example.com", // New field!
  "registered": true,      // New field!
  "metadata": {            // New nested object!
    "source": "web"
  }
}

// Elasticsearch AUTO-CREATES mapping (dynamic mapping):
{
  "name": {"type": "text", "fields": {"keyword": {"type": "keyword"}}}, // Indexed both ways!
  "age": {"type": "long"},          // Indexed + DocValues
  "email": {"type": "text", "fields": {"keyword": {"type": "keyword"}}}, // Indexed both ways!
  "registered": {"type": "boolean"}, // DocValues
  "metadata": {"properties": {
    "source": {"type": "text", "fields": {"keyword": {"type": "keyword"}}} // Indexed!
  }}
}

Result: EVERYTHING gets indexed by default!
```

#### Controlling Dynamic Mapping

```json
PUT /my_index
{
  "mappings": {
    "dynamic": "false",  // New fields ignored for indexing
    // OR
    "dynamic": "strict", // New fields cause error
    // OR  
    "dynamic": true,     // Default - index everything
    
    "properties": {
      // Explicitly mapped fields
    }
  }
}

// Per-field dynamic templates:
{
  "dynamic_templates": [
    {
      "strings_as_keywords": {
        "match_mapping_type": "string",
        "mapping": {
          "type": "keyword",
          "index": false  // Don't index any new string fields!
        }
      }
    }
  ]
}
```

### Data Type Indexing Strategies

#### Text Fields
- **Structure**: Inverted index (.tim, .doc, .pos files)
- **Search**: O(log n) term lookup + posting list scan
- **Example**: "matrix" → [doc1, doc5, doc89]
- **Can disable**: `"index": false` to save space

#### Numeric Fields (Integer, Float, Double)
- **Structure**: BKD tree (Block K-D tree) in .dii/.dim files
- **Search**: O(log n) for point/range queries
- **Storage**: Also in DocValues (.dvd) for sorting/aggregations
- **No full scan needed!**

#### Boolean Fields
- **Structure**: DocValues + optional inverted index
- **Storage**: Bit-packed in .dvd files (1 bit per doc)
- **Search**: Direct bitmap operations, very fast
- **Example**: "is_active" → [1,0,1,1,0,0,1...]

#### Date Fields
- **Structure**: Stored as milliseconds since epoch (long)
- **Indexed**: Same as numeric (BKD tree)
- **Search**: Efficient range queries

#### Keyword Fields (Exact Match Strings)
- **Structure**: Inverted index + DocValues
- **No analysis**: Stored as-is, not tokenized
- **Search**: O(1) hash lookup or O(log n) term lookup

### IMPORTANT: One Set of Files for ALL Fields!

#### How Fields Share Index Files
```
Segment_0 contains ALL fields in shared files:

.tim/.tip files (Terms dictionary):
├── "apple" → field:title, docs:[1,5,9]
├── "banana" → field:description, docs:[2,4]
├── "cart" → field:title, docs:[3,7]
├── "dog" → field:description, docs:[1,8]
└── ALL text fields mixed together!

.dim/.dii files (Numeric index):
├── field:price → BKD tree root
├── field:quantity → BKD tree root
├── field:rating → BKD tree root
└── ALL numeric fields in same file!

.dvd/.dvm files (DocValues):
├── field:price → column data
├── field:category → column data
├── field:is_active → column data
└── ALL DocValue fields in same file!
```

#### How Multiple Fields Are Indexed in Same Sorted File

```
The Key: Field ID + Term creates unique sorted entries!

During segment creation (remember, segments are immutable):

Step 1: Collect all terms from all fields
Step 2: Prefix each with field ID
Step 3: Sort EVERYTHING together
Step 4: Write once to .tim file

Example sorting:
Raw terms:
- title: "matrix", "batman"  
- description: "apple", "matrix"
- category: "action"

After prefixing and sorting:
[0]action     (field 0 = category)
[1]apple      (field 1 = description)
[1]matrix     (field 1 = description)
[2]batman     (field 2 = title)
[2]matrix     (field 2 = title)

All in ONE sorted FST in .tim file!
```

#### Why This Works - The Sorting Magic

```
Binary/Numeric field IDs ensure proper ordering:

Using field IDs (more efficient):
[0x00]matrix  (field 0)
[0x01]matrix  (field 1)
[0x02]apple   (field 2)

Sorted order in .tim:
[0x00]matrix → posting_list_1
[0x01]matrix → posting_list_2  
[0x02]apple  → posting_list_3

The compound key (fieldID + term) maintains:
1. Unique entries per field
2. Single sorted order
3. Efficient binary search
```

#### The Critical Insight: Build Once, Then Immutable

```
Why this works ONLY because segments are immutable:

DURING BUILD (can sort everything):
- Collect ALL terms from ALL fields
- Sort them together with field prefixes
- Build one FST with everything
- Write to disk
- FREEZE - Never modify again!

DURING SEARCH (just read):
- Know exactly where to look: [fieldID]term
- Single binary search/FST traversal
- No conflicts because field prefix makes unique

If segments were MUTABLE:
- Would need separate structures per field
- Or complex locking/merging on updates
- That's why traditional databases often use separate indexes!
```

#### Example: How "matrix" is Stored for Multiple Fields

```
Document:
{
  "title": "The Matrix",
  "description": "A movie about the matrix",
  "tags": ["matrix", "sci-fi"]
}

In the shared .tim file:
[field:description]matrix → {docs:[1], positions:[5]}
[field:tags]matrix → {docs:[1], positions:[0]}
[field:tags]sci-fi → {docs:[1], positions:[1]}
[field:title]matrix → {docs:[1], positions:[1]}
[field:title]the → {docs:[1], positions:[0]}

All in ONE file, distinguished by field prefix!
```

#### How Tokenization Preserves Field Information

```python
# CRITICAL: Each field has its OWN analyzer!
field_analyzers = {
    "title": standard_analyzer,        # Lowercase + standard tokenization
    "description": english_analyzer,    # Stemming + stop words
    "product_id": keyword_analyzer,    # No tokenization!
    "tags": lowercase_analyzer          # Just lowercase
}

Document:
{
    "title": "The Matrix",
    "description": "Discovering reality",
    "product_id": "DVD-1234",
    "tags": ["Sci-Fi", "Action"]
}

# Step 1: Field-specific tokenization
title_tokens = standard_analyzer("The Matrix")
    → ["the", "matrix"]
    
description_tokens = english_analyzer("Discovering reality")
    → ["discov", "real"]  # Stemmed!
    
product_id_tokens = keyword_analyzer("DVD-1234")
    → ["DVD-1234"]  # Kept as-is!
    
tags_tokens = lowercase_analyzer(["Sci-Fi", "Action"])
    → ["sci-fi", "action"]

# Step 2: Attach field ID to EVERY token
tokens_with_field_id = [
    (0, "the"),        # field 0 = title
    (0, "matrix"),     # field 0 = title
    (1, "discov"),     # field 1 = description
    (1, "real"),       # field 1 = description
    (2, "DVD-1234"),   # field 2 = product_id
    (3, "sci-fi"),     # field 3 = tags
    (3, "action")      # field 3 = tags
]

# Step 3: Sort and index
sorted_tokens = [
    (0, "matrix"),
    (0, "the"),
    (1, "discov"),
    (1, "real"),
    (2, "DVD-1234"),
    (3, "action"),
    (3, "sci-fi")
]

# Result in .tim file:
[0]matrix     → docs:[1]
[0]the        → docs:[1]
[1]discov     → docs:[1]
[1]real       → docs:[1]
[2]DVD-1234   → docs:[1]
[3]action     → docs:[1]
[3]sci-fi     → docs:[1]
```

#### The Build Process (Segment is Built Once, Then Immutable)

```python
# Detailed segment building showing field tracking:
def build_segment(documents):
    all_terms = []
    
    # Step 1: Extract all terms from all documents
    for doc_id, doc in enumerate(documents):
        for field_name, field_value in doc.fields:
            # Get field ID (consistent across segment)
            field_id = get_field_id(field_name)
            
            # Use field-specific analyzer!
            analyzer = get_analyzer_for_field(field_name)
            tokens = analyzer(field_value)
            
            for position, token in enumerate(tokens):
                # CRITICAL: Store field ID with EVERY term
                term_entry = {
                    'field_id': field_id,
                    'term': token,
                    'doc_id': doc_id,
                    'position': position
                }
                all_terms.append(term_entry)
    
    # Step 2: Sort by (field_id, term)
    all_terms.sort(key=lambda x: (x['field_id'], x['term']))
    
    # Step 3: Group by (field_id, term) for posting lists
    grouped = group_by_field_and_term(all_terms)
    
    # Step 4: Build FST with field-prefixed terms
    fst_builder = FST()
    for (field_id, term), postings in grouped.items():
        # The key includes field ID!
        key = f"[{field_id}]{term}"
        fst_builder.add(key, postings)
    
    write_to_file("segment_0.tim", fst_builder.build())
    # Now segment_0.tim is IMMUTABLE!
```

#### Why "matrix" in Different Fields Are COMPLETELY SEPARATE

```
Same word, different fields = DIFFERENT index entries!

Document:
{
    "title": "Matrix",
    "plot": "Neo discovers the matrix"
}

After field-specific analysis:
title → standard_analyzer("Matrix") → ["matrix"]
plot → english_analyzer("Neo discovers the matrix") → ["neo", "discov", "matrix"]

In the index (.tim file):
[0]matrix → docs:[1], positions:[0]    # From title field
[1]discov → docs:[1], positions:[1]    # From plot field  
[1]matrix → docs:[1], positions:[2]    # From plot field (DIFFERENT from title!)
[1]neo    → docs:[1], positions:[0]    # From plot field

Key insight:
- [0]matrix and [1]matrix are COMPLETELY DIFFERENT entries
- They never mix or interfere
- Field ID is part of the term's identity!
```

#### How Field Information Is Never Lost

```
The Journey of a Token:

1. Original text: "The Matrix" (in title field)
                    ↓
2. Tokenization: ["The", "Matrix"]
                    ↓
3. Analysis (standard_analyzer): ["the", "matrix"]
                    ↓
4. Add field ID: [(field:0, "the"), (field:0, "matrix")]
                    ↓
5. Sort with others: All terms from all fields
                    ↓
6. Store in FST: [0]the, [0]matrix
                    ↓
7. Search query "title:matrix" → Look for [0]matrix ONLY

Field information is preserved at EVERY step!
```

#### Different Analyzers = Different Tokens

```
Same text in different fields:

Document:
{
    "title": "Running Shoes",        # standard analyzer
    "description": "Running Shoes",   # english analyzer
    "category": "Running Shoes"       # keyword analyzer
}

Results in index:
[0]running → from title (lowercase)
[0]shoes   → from title (lowercase)
[1]run     → from description (stemmed!)
[1]shoe    → from description (stemmed!)
[2]Running Shoes → from category (exact, no tokenization!)

5 different entries for the same original text!
Each field's analyzer creates different tokens.
```

#### Quick Reference: Field ID Tracking

| Stage | What Happens | Example |
|-------|-------------|---------|
| **Document Input** | Raw text per field | `title: "The Matrix"` |
| **Field Analyzer** | Each field uses its own analyzer | `title → standard_analyzer` |
| **Tokenization** | Field-specific tokens created | `["the", "matrix"]` |
| **Field ID Added** | Every token tagged with field ID | `[(0,"the"), (0,"matrix")]` |
| **Sorting** | Sort by (fieldID, term) | `[0]matrix, [0]the, [1]matrix...` |
| **FST Storage** | Field ID is part of the key | `"[0]matrix" → posting_list` |
| **Search** | Query specifies field | `title:matrix → search for [0]matrix` |
| **Result** | Only finds terms from correct field | Returns docs with "matrix" in title only |

#### How Search Works with Combined Fields

```
Query: title:"matrix"

1. Determine field ID:
   title = field 0

2. Convert to internal search:
   Search for: [0]matrix (NOT just "matrix")

3. FST traversal in .tim:
   [0]matrix     ← FOUND! This is from title
   [1]matrix     ← Ignored (different field - description)
   [2]matrix     ← Ignored (different field - tags)

4. Return posting list for [0]matrix only

The search ONLY finds "matrix" from the title field!
```

#### Why Not Separate Files Per Field?

```
Problems with separate files:
1. OS file handle limits (10k fields = 10k files!)
2. Many small files = inefficient I/O
3. Can't share common prefixes across fields
4. More memory for multiple FSTs

Benefits of combined approach:
1. One FST for everything (memory efficient)
2. Single file read can serve multiple field queries
3. Better compression (similar terms together)
4. Simpler segment management
```

**NOT like this:**
```
❌ WRONG - Elasticsearch does NOT do this:
title.tim      // Separate file for title field
description.tim // Separate file for description
price.dim      // Separate file for price
```

**Actually like this:**
```
✅ CORRECT - All fields share segment files:
segment_0.tim  // Contains ALL text fields
segment_0.dim  // Contains ALL numeric fields
segment_0.dvd  // Contains ALL DocValues
```

#### Why Share Files? Performance & Storage Benefits

```
Benefits of shared files:
1. Fewer file handles (important for OS limits)
2. Better compression (similar terms across fields)
3. Single FST for all text → better memory usage
4. Fewer disk seeks during multi-field queries

Example file count:
With 100 fields:
  Separate files: 100 × 10 file types = 1000 files per segment!
  Shared files: ~12-15 files per segment

With 10 segments:
  Separate: 10,000 files!
  Shared: 120-150 files
```

#### Per-Segment File List (All Fields Included)

```
segment_0/
├── .tim  (4MB)   - Terms for ALL text/keyword fields
├── .tip  (100KB) - Terms index for ALL text/keyword fields  
├── .doc  (10MB)  - Postings for ALL text/keyword fields
├── .pos  (30MB)  - Positions for ALL text fields with positions
├── .dvd  (15MB)  - DocValues for ALL fields with doc_values=true
├── .dvm  (1KB)   - DocValues metadata
├── .dim  (5MB)   - BKD trees for ALL numeric fields
├── .dii  (1KB)   - BKD tree index
├── .fdt  (100MB) - ALL stored fields (_source)
├── .fdx  (1MB)   - Stored fields index
├── .si   (1KB)   - Segment info
└── .del  (125KB) - Deletion bitset (if any deletes)

Total: ~12 files for unlimited fields!
```

### Core Files and What They Store

#### 1. **Terms Index (.tip)**
```
Purpose: Quick lookup index for terms dictionary
Content: Block offsets and term ranges

Example:
["abandon-academy"] → offset: 0x0000
["matrix-maze"]     → offset: 0x8000
["zebra-zoo"]       → offset: 0xF000

Used for: Binary search to find term blocks
```

#### 2. **Terms Dictionary (.tim)**
```
Purpose: All unique terms and their metadata
Content: Terms + pointers to other files

Example Entry:
"matrix" → {
  docFreq: 5,           // Appears in 5 documents
  totalTermFreq: 12,    // 12 total occurrences
  docPointer: 0x50000,  // Offset in .doc file
  posPointer: 0x30000,  // Offset in .pos file
  payPointer: 0x10000   // Offset in .pay file
}
```

#### 3. **Posting Lists (.doc)**
```
Purpose: Which documents contain each term
Content: Document IDs + term frequencies

Structure at offset 0x50000:
[NumDocs: 5]
[DocIDs: 1, 45, 89, 234, 567] (delta encoded)
[Frequencies: 2, 1, 3, 1, 5]

Used for: Term queries, boolean queries
```

#### 4. **Positions (.pos)**
```
Purpose: Where terms appear in documents
Content: Position information for phrase queries

Structure at offset 0x30000:
[NumDocs: 5]
[Doc1: NumPos=2, Positions=[15, 127]]
[Doc2: NumPos=1, Positions=[87]]
[Doc3: NumPos=3, Positions=[10, 45, 203]]

Used for: Phrase queries, proximity queries
```

#### 5. **Stored Fields (.fdt/.fdx)**
```
Purpose: Original document data
Content: Compressed original JSON/field values

Example:
Doc1 → {
  "_source": {
    "name": "Matrix DVD",
    "description": "...",
    "price": 19.99
  }
}

Used for: Returning search results
```

#### 6. **DocValues (.dvd/.dvm)**
```
Purpose: Column-oriented storage for sorting/aggregations
Content: Document → value mapping

Example (price field):
Doc1 → 19.99
Doc2 → 29.99
Doc3 → 9.99
...

Used for: Sorting, aggregations, scripts
```

#### 7. **Norms (.nvd/.nvm)**
```
Purpose: Field length normalization
Content: Per-field normalization factors

Example:
Doc1, title field → norm: 0.5 (short title)
Doc2, title field → norm: 0.2 (long title)

Used for: Scoring (shorter fields score higher)
```

#### 8. **Term Vectors (.tvd/.tvx)**
```
Purpose: Term statistics per document
Content: Terms + frequencies + positions per doc

Example:
Doc1 → {
  "matrix": {freq: 2, positions: [5, 15]},
  "hacker": {freq: 1, positions: [3]}
}

Used for: More-like-this queries, highlighting
```

#### 9. **Deletions (.del)**
```
Purpose: Mark deleted documents
Content: Bitset of deleted docs

Example:
[0, 1, 0, 0, 1] → Docs 2 and 5 are deleted

Used for: Filtering out deleted docs from results
```

#### 10. **Numeric Index (.dii/.dim)**
```
Purpose: Index for numeric fields (int, float, double)
Content: BKD tree structure for efficient range queries

BKD Tree Example (price field):
              [0-100]
             /       \
        [0-50]       [51-100]
        /    \        /      \
    [0-25] [26-50] [51-75] [76-100]
    
Leaf nodes contain: [docID, value] pairs
Doc1: 19.99, Doc2: 29.99, Doc3: 9.99

Used for: Range queries, numeric comparisons
```

### How Different Data Types Are Searched

#### Numeric Range Query
```
Query: price:[10 TO 50]

Using BKD Tree:
1. Navigate tree to find range [10-50]
2. Collect all docIDs in matching leaf nodes
3. No need to scan all documents!
Time: O(log n + k) where k = matching docs

Alternative with DocValues (if no BKD):
- Would need to scan all values: O(n)
- BKD tree makes this much faster!
```

#### Boolean Field Search
```
Field: "is_active" (boolean)

Storage in DocValues:
Doc1: 1 (true)
Doc2: 0 (false)  
Doc3: 1 (true)
Doc4: 1 (true)

Packed as bitmap: [1011...]

Query: is_active:true
1. Load bitmap from .dvd file
2. Return docs where bit = 1
3. Very fast bit operations!
```

#### Float/Double Precision
```
Field: "rating" (float)

BKD Tree splits on actual values:
         [0.0 - 5.0]
        /           \
   [0.0-2.5]      [2.5-5.0]
   /       \       /       \
[0-1.25] [1.25-2.5] [2.5-3.75] [3.75-5.0]

Query: rating:[4.5 TO 5.0]
- Direct navigation to rightmost leaf
- No floating point comparison for all docs!
```

#### Multi-dimensional Numeric (Geo Points)
```
Field: "location" (lat, lon)

2D BKD Tree:
- Alternates between splitting on lat/lon
- Efficiently handles "find points in bounding box"

Query: Find within 10km of point
1. Convert to bounding box
2. Use BKD tree to find candidates
3. Filter by actual distance
```

### Deep Dive: BKD Trees for Numeric Data

#### What is a BKD Tree?
```
Block K-Dimensional Tree:
- Specialized for numeric range queries
- Each node splits data on one dimension
- Leaf blocks contain actual (docID, value) pairs
- Optimized for disk storage (block-oriented)
```

#### How BKD Tree is Built
```
Example: Indexing prices [15.99, 29.99, 9.99, 45.00, 12.50, 89.99]

Step 1: Sort by value
[9.99, 12.50, 15.99, 29.99, 45.00, 89.99]

Step 2: Build tree (simplified)
                [9.99 - 89.99]
               /              \
        [9.99 - 29.99]    [45.00 - 89.99]
        /           \         /         \
   [9.99,12.50]  [15.99,29.99]  [45.00]  [89.99]

Step 3: Store in .dim file
- Internal nodes: Split values + child pointers
- Leaf nodes: Arrays of (docID, value) pairs
```

#### BKD vs Full Scan Performance
```
Scenario: 10 million products, find price between $50-$100

Full Scan (without index):
for each doc in 10_million_docs:
    if doc.price >= 50 and doc.price <= 100:
        add to results
Time: O(n) = 10 million comparisons ≈ 500ms

BKD Tree Search:
1. Navigate to $50 in tree: ~20 comparisons (log₂ 10M)
2. Collect matching leaf blocks
3. Read only relevant blocks from disk
Time: O(log n + k) ≈ 5ms for 10k matches

Speedup: 100x faster!
```

#### Why Not Use Inverted Index for Numerics?
```
Problem with inverted index for numbers:
- Would need one term per unique value
- Float field could have millions of unique values
- Range query would need to check many terms

Example - Price field with 0.01 precision:
Range [10.00 to 20.00] = 1000 different terms!
Would need to read 1000 posting lists

BKD tree:
Same range query = navigate to 2-3 leaf nodes
Much more efficient!
```

## Read Path

### Search Query Flow
```
Query → Parse → Search Multiple Segments → Merge Results → Score → Return
```

### Detailed Read Process

#### Step 1: Query Parsing
```
Query: "matrix hacker"
         ↓
Parsed: {
  type: "boolean",
  must: [
    {term: "matrix"},
    {term: "hacker"}
  ]
}
```

#### Step 2: Term Lookup
```
For term "matrix":
1. Binary search in .tip → Find block at 0x8000
2. Load block from .tim → Find "matrix" entry
3. Get docPointer: 0x50000
4. Read .doc at 0x50000 → Get document list [1, 45, 89, 234, 567]
```

#### Step 3: Multi-Segment Search
```
Search across all segments:
segment_0: "matrix" → [1, 45]
segment_1: "matrix" → [89, 234]
segment_2: "matrix" → [567, 890]

Apply deletions:
- Check segment_0.del → Doc 45 deleted
- Final: [1, 89, 234, 567, 890]
```

#### Step 4: Query Types Examples

##### Boolean Query (AND)
```
"matrix" AND "hacker":
matrix_docs: [1, 45, 89, 234, 567]
hacker_docs: [1, 67, 89, 445, 567]
Result: [1, 89, 567] (intersection)
```

##### Phrase Query
```
"the matrix":
1. Get docs with both terms
2. Read positions from .pos files
3. Check if "the" position + 1 = "matrix" position
4. Return only docs with consecutive positions
```

##### Range Query (Numeric)
```
price:[10 TO 50]:
1. Use DocValues (.dvd files)
2. Scan column for values in range
3. Collect matching doc IDs
```

#### Step 5: Scoring (TF-IDF/BM25)
```python
def calculate_score(doc_id, term):
    tf = get_term_frequency(doc_id, term)  # From .doc
    idf = log(total_docs / docs_with_term)  # From .tim
    norm = get_field_norm(doc_id)           # From .nvd
    
    score = tf * idf * norm
    return score
```

#### Step 6: Result Assembly
```
For each matching doc:
1. Calculate relevance score
2. Sort by score
3. Read _source from .fdt
4. Return top N results

Response:
{
  "hits": {
    "total": 3,
    "hits": [
      {
        "_id": "1",
        "_score": 2.5,
        "_source": {
          "name": "Matrix DVD",
          "description": "..."
        }
      }
    ]
  }
}
```

## Segment Management

### Segment Lifecycle

#### Creation
```
Time: 0s
Buffer: Empty → Receiving documents

Time: 1s (refresh interval)
Buffer: 5MB → Flush to segment_0
New Buffer: Empty

Time: 2s
Buffer: 3MB → Flush to segment_1
```

#### Merging
```
Background Merge Process:
segment_0 (1MB) + segment_1 (1MB) + segment_2 (1MB)
                    ↓
            segment_merged_0 (3MB)

Benefits:
- Fewer files to search
- Better compression
- Removed deleted docs
```

### Merge Policy
```
Tier-based merging:
- Segments < 2MB: Merge when > 10 segments
- Segments 2-5MB: Merge when > 10 segments
- Segments > 5GB: Rarely merged

Configuration:
index.merge.policy.max_merge_at_once: 10
index.merge.policy.segments_per_tier: 10
index.merge.policy.max_merged_segment: 5gb
```

## Memory vs Disk

### Memory Structures
```
In RAM:
├── Index Buffer (10% heap default)
│   └── Current documents being indexed
├── Query Cache
│   └── Cached query results
├── Field Data Cache
│   └── Text fields loaded for sorting
├── Terms Index (.tip files)
│   └── Often memory-mapped
└── OS Page Cache
    └── Recently accessed index files
```

### Disk Structures
```
On Disk:
├── Segment Files (immutable)
│   ├── .tim, .doc, .pos (inverted index)
│   ├── .dvd (columnar storage)
│   └── .fdt (document storage)
├── Translog
│   └── Write-ahead log for durability
└── Commit Points
    └── segments_N files
```

### Performance Characteristics

#### Write Performance
- Documents/second: 10,000-100,000 (depends on size)
- Refresh interval: 1s (tunable)
- Flush threshold: 512MB or 30min
- Segment merge: Background, throttled

#### Read Performance
- Simple term query: 1-10ms
- Phrase query: 10-50ms
- Aggregations: 50-500ms
- Depends on: index size, query complexity, caching

### Optimization Tips

#### For Indexing
```bash
# Disable refresh during bulk indexing
PUT /my_index/_settings
{
  "refresh_interval": "-1"
}

# Re-enable after bulk load
PUT /my_index/_settings
{
  "refresh_interval": "1s"
}
```

#### For Searching
```bash
# Warm up filesystem cache
POST /my_index/_search
{
  "query": {"match_all": {}},
  "size": 0,
  "aggs": {
    "load_cache": {
      "terms": {"field": "common_field"}
    }
  }
}
```

## Performance Comparison: Text vs Numeric vs Boolean

### Search Performance by Data Type

| Data Type | Index Structure | Search Complexity | Example Query | Typical Time |
|-----------|----------------|-------------------|---------------|--------------|
| Text | Inverted Index | O(log n) + posting scan | "matrix" | 1-10ms |
| Integer | BKD Tree | O(log n + k) | age:[25 TO 35] | 1-5ms |
| Float | BKD Tree | O(log n + k) | price:[9.99 TO 49.99] | 1-5ms |
| Boolean | Bitmap | O(1) | is_active:true | <1ms |
| Date | BKD Tree (as long) | O(log n + k) | date:[2024-01-01 TO NOW] | 1-5ms |
| Keyword | Inverted Index | O(log n) | status:"completed" | 1-3ms |

### Storage Efficiency

```
1 Million Documents Example:

Text Field ("description"):
- Inverted index: 100MB (.tim + .doc + .pos)
- Many unique terms, positions needed

Numeric Field ("price"):
- BKD tree: 8MB (.dim files)
- DocValues: 4MB (.dvd files)
- Total: 12MB (8x smaller than text!)

Boolean Field ("is_active"):
- DocValues: 125KB (1 bit per doc)
- Optional inverted index: 1MB
- Total: ~1.1MB (100x smaller than text!)

Date Field ("created_at"):
- Stored as long (8 bytes per doc)
- BKD tree: 10MB
- DocValues: 8MB
- Total: 18MB
```

### Query Examples: No Full Scans!

#### Numeric Range (Using BKD Tree)
```json
GET /products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 10.00,
        "lte": 50.00
      }
    }
  }
}

Execution:
1. Load BKD tree for price field
2. Navigate to nodes covering [10, 50]
3. Collect docIDs from matching leaf nodes
4. NO scanning of all documents needed!
```

#### Boolean Query (Using Bitmap)
```json
GET /users/_search
{
  "query": {
    "term": {
      "is_active": true
    }
  }
}

Execution:
1. Load bitmap from DocValues
2. Return all docs where bit = 1
3. Single pass through bitmap
4. Extremely fast!
```

#### Combined Query (Text + Numeric + Boolean)
```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {"match": {"name": "laptop"}},      // Inverted index
        {"range": {"price": {"lte": 1000}}}, // BKD tree
        {"term": {"in_stock": true}}         // Bitmap
      ]
    }
  }
}

Execution:
1. Get docs with "laptop" from inverted index → [1,5,9,12]
2. Get docs with price ≤ 1000 from BKD tree → [1,3,5,7,9,11]
3. Get docs with in_stock=true from bitmap → [1,2,3,5,8,9,10]
4. Intersect all three → [1,5,9]
5. Each uses its optimal index structure!
```

## Quick Reference: What Gets Indexed?

### By Default (Dynamic Mapping)
✅ **Indexed Automatically:**
- All text fields (searchable + keyword subfield)
- All numeric fields (integers, floats)
- All date fields
- All boolean fields
- All keyword fields
- All nested objects (recursively)

❌ **Not Indexed:**
- Fields with `"index": false`
- Fields with `"enabled": false`
- Fields inside objects with `"enabled": false`
- Binary data fields
- Fields excluded by dynamic templates

### Storage Breakdown Per Field Type
```
For 1M documents:

Text field "description":
✓ Inverted index: 100-200MB     if index: true (default)
✗ No index: 0MB                 if index: false
✓ _source: ~1GB                 always stored
✓ DocValues: N/A                text fields don't use DocValues

Numeric field "price":
✓ BKD tree: 8-12MB              if index: true (default)
✗ No index: 0MB                 if index: false
✓ DocValues: 4-8MB              if doc_values: true (default)
✓ _source: ~8MB                 always stored

Boolean field "active":
✗ Usually no inverted index     unless explicitly set
✓ DocValues: 125KB              if doc_values: true (default)
✓ _source: ~1MB                 always stored

Object field "metadata":
✓ Each property indexed          if enabled: true (default)
✗ Stored as blob only           if enabled: false
✓ _source: varies               always stored
```

## Key Concepts Summary

1. **Segments are Immutable**: Once written, never modified
2. **Updates = Delete + Insert**: Old doc marked deleted, new doc added
3. **Near Real-Time**: 1-second refresh interval by default
4. **Multiple Segment Search**: Queries run against all segments, results merged
5. **Background Merging**: Consolidates segments for efficiency
6. **Inverted Index**: Terms point to documents (for text)
7. **BKD Trees**: K-dimensional trees for numeric ranges
8. **Column Storage**: DocValues for analytics/sorting
9. **Compression**: Various techniques (VInt, delta encoding, LZ4/DEFLATE)
10. **No Full Scans**: Every data type has optimized index structures

## File Size Examples (1M documents)

```
Typical segment with 100k documents:
.tip: 1MB      (terms index)
.tim: 10MB     (terms dictionary)
.doc: 50MB     (posting lists)
.pos: 150MB    (positions)
.dvd: 40MB     (docvalues)
.fdt: 500MB    (stored fields, compressed)
.fdx: 1MB      (field index)

Total: ~750MB per 100k docs
Compression ratio: ~3-5x from original JSON
```
