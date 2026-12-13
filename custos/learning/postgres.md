# Approach to Database Design

**Third Normal Form** (3NF)
- 1NF: Atomic data
- 2NF: No partial dependencies
- 3NF: No transitive dependencies

**Boyce-Codd Normal Form** (BCNF)
- When a non-prime attribute depends on an attribute that's part of a composite key

**Primary Keys**
- Default `BIGINT` using `GENERATED ALWAYS AS IDENTITY` or time-ordered `UUIDv7` (prevent B-tree index fragmentation)

**Dynamic, Unstructured or Append-Only Data**
- Use `JSONB`

**Naming Conventions**
- Snake case

**Self-Documenting Schema**
- Attach `COMMENT ON TABLE` and `COMMENT ON COLUMN`