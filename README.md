# Neo4j Learning Journey — Day 2: Cypher Fundamentals

## 📋 Mentor Setup (Rules)

- **Language:** Roman English (Urdu/Hindi in Latin script)
- **Style:** Friendly, peer/tutor-like, to the point
- **Method:** Concept-first explanation, real-world examples, no shortcuts
- **Check:** Chota exercise after har concept

**Progress:**
- ✅ Neo4j Fundamentals — Completed
- ✅ Cypher Fundamentals — Completed (Certificate issued: July 2, 2026)
- ⏭️ Next: Importing Data / Python Integration (TBD)

---

## 🧠 Core Concepts Covered

### 1. Cypher Pattern Syntax
- Nodes → `()`
- Label → `(:Person)`
- Relationship → `(:Person)--(:Movie)`
- Direction → `-->` or `<--`
- Relationship type → `[:ACTED_IN]`
- Properties → `{name: 'Tom Hanks'}`

**Example:**
```cypher
(m:Movie {title: 'Cloud Atlas'})<-[:ACTED_IN]-(p:Person)
```
Matlab: "Sab log jinhone Cloud Atlas mein act kiya."

---

### 2. MATCH Clause
Data retrieve karne ke liye — SQL ke `FROM` jaisa.

```cypher
MATCH (p:Person)
RETURN p
```

---

### 3. Variables & RETURN
Variable node se pehle likhte hain (`p`, `m`), phir usay `RETURN` karte hain.

---

### 4. Filtering by Property (Inline Braces)
```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN p
```

---

### 5. Accessing Properties (Dot Notation)
```cypher
RETURN p.born
```
Poori node ki jagah sirf specific property nikalna.

---

### 6. Case Sensitivity
- Labels, properties, variables → case-sensitive
- Keywords (MATCH, RETURN) → case-insensitive, lekin UPPERCASE best practice hai
- Convention: Labels → `CamelCase`, properties/variables → `camelCase`, keywords → `UPPERCASE`

---

### 7. WHERE Clause
Inline `{}` ka alternative — zyada flexible jab multiple conditions lagani hon.

```cypher
MATCH (p:Person)
WHERE p.name = 'Tom Hanks' OR p.name = 'Rita Wilson'
RETURN p.name, p.born
```

**OR vs AND:**
- Same property, different possible values → `OR`
- Different properties, dono true chahiye → `AND`

```cypher
WHERE p.name = 'Tom Hanks' AND p.born = 1956
```

---

### 8. Range Conditions
```cypher
WHERE 2000 <= m.released <= 2003
-- ya
WHERE m.released >= 2000 AND m.released <= 2003
```

---

### 9. Empty/Anonymous Nodes
```cypher
MATCH (p:Person)-[:ACTED_IN]->()
```
`()` = koi bhi node, koi filter nahi. `(:Movie)` likhne se sirf Movie type node match hoga.

---

### 10. keys() Function
```cypher
RETURN keys(p)
```
Node ki saari property **names** (keys) ki list deta hai, values nahi.

---

### 11. STARTS WITH
```cypher
WHERE p.name STARTS WITH 'Michael'
```
Naam ke starting characters match karta hai.

---

### 12. SET Clause (Writing Data)
Property update/add karne ke liye. Multiple properties **comma** se separate hoti hain (AND nahi).

```cypher
MATCH (m:Movie {title: 'Get Out'})
SET m.tagline = "Gripping, scary, witty and timely!", m.released = 2017
RETURN m.title, m.tagline, m.released
```

---

### 13. MERGE Clause
`MATCH` + `CREATE` ka combo — pehle check karta hai node/relationship exist karta hai ya nahi.
- Exist karta hai → kuch nahi karta (duplicate nahi banta)
- Exist nahi karta → naya create karta hai

```cypher
MATCH (p:Person {name: 'Michael Caine'})
MATCH (m:Movie {title: 'The Dark Knight'})
MERGE (p)-[:ACTED_IN]->(m)
```

**Advanced MERGE with ON CREATE / ON MATCH:**
```cypher
MERGE (p:Person {name: 'McKenna Grace'})
ON CREATE SET p.createdAt = datetime()
ON MATCH SET p.updatedAt = datetime()
SET p.born = 2006
RETURN p
```
- `ON CREATE SET` → sirf tab chalega jab node naya bane
- `ON MATCH SET` → sirf tab chalega jab node pehle se ho
- Dono mein se sirf ek chalega, kabhi dono nahi

---

## 🎯 Challenge Solved: Creating a Relationship

**Task:** Daniel Kaluuya aur "Get Out" movie ke beech ACTED_IN relationship banao.

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MERGE (m:Movie {title: 'Get Out'})
MERGE (p)-[:ACTED_IN]->(m)
RETURN p, m
```

---

## ✅ Result
**Cypher Fundamentals course completed on July 2, 2026** — Certificate issued by Neo4j GraphAcademy.

---

## 📌 Next Steps
- [ ] Confirm next course from GraphAcademy dashboard (likely: Importing Data / Python Integration)
- [ ] Continue Day-by-Day structured learning in Roman English with concept-first approach
