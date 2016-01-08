
HTTP Method: **GET**

---

**Request**
Request query parameters

* locus, locus name or URI
* term, Sequence Ontology (SO) term name, accession, or URI
* rank, feature rank, must be at least 1
* accession, accession, must be at least 1

**Response**

Response HTTP OK 200

Response body application/json

*Example*
```json
{
  "locus": "HLA-V",
  "term": "exon",
  "rank": 1,
  "accession": 1,
  "sequence": "ACTG" 
}
```

HTTP Method: **POST**

---

Request body application/json, 
specify 
* locus
* term
* rank
* sequence

*Example*

```json
{
  "locus": "HLA-V",
  "term": "exon",
  "rank": 1,
  "sequence": "ACTG"
}
```
 
**Response**

Response HTTP OK 200

Response body application/json

```json
{
  "locus": "HLA-V",
  "term": "exon",
  "rank": 1,
  "accession": 1,
  "sequence": "ACTG" 
}
```

**PUT**, **PATCH** and **DELETE** not supported. 