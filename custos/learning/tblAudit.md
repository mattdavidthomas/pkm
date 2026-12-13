[Let’s Build Production-Ready Audit Logs in PostgreSQL | by Sehban Alam | Medium](https://medium.com/@sehban.alam/lets-build-production-ready-audit-logs-in-postgresql-7125481713d8)
[What is Third Normal Form (3NF)? A Beginner-Friendly Guide | DataCamp](https://www.datacamp.com/tutorial/third-normal-form)

| Field Name         | Type                                                                   |
| ------------------ | ---------------------------------------------------------------------- |
| `event_id`         | `BIGSERIAL PRIMARY KEY`                                                |
| `schema_name`      | `TEXT NOT NULL`                                                        |
| `table_name`       | `TEXT NOT NULL`                                                        |
| `user_name`        | `TEXT NOT NULL`                                                        |
| `application_name` | `TEXT`                                                                 |
| `client_address`   | `INET`                                                                 |
| `action_type`      | `TEXT NOT NULL CHECK (action_type IN ('INSERT', 'UPDATED', 'DELETE'))` |
| `row_data`         | `JSONB`                                                                |
| `changed_fields`   | `JSONB`                                                                |
| `action_timestamp` | `NOT NULL DEFAULT CURRENT_TIMESTAMP`                                   |
| `transaction_id`   | `BIGINT DEFAULT txid_current()`                                        |
| `statement_only`   | `TEXT`                                                                 |
| `additional_info`  | `JSONB`                                                                |

```
-- Create a dedicated schema for audit functionality  
CREATE SCHEMA IF NOT EXISTS audit;  
GRANT USAGE ON SCHEMA audit TO app_user;  
  
-- Create the audit log table with comprehensive tracking  
CREATE TABLE IF NOT EXISTS audit.logged_actions (  
-- Primary key: BIGSERIAL for virtually unlimited growth  
event_id BIGSERIAL PRIMARY KEY,  
  
-- Table identification  
schema_name TEXT NOT NULL,  
table_name TEXT NOT NULL,  
  
-- User and session tracking  
user_name TEXT NOT NULL,  
application_name TEXT,  
client_address INET,  
  
-- Action details  
action_type TEXT NOT NULL  
CHECK (action_type IN ('INSERT', 'UPDATE', 'DELETE')),  
  
-- JSONB for flexible data storage  
row_data JSONB, -- Original row (UPDATE/DELETE)  
changed_fields JSONB, -- New/changed values  
  
-- Timing and transaction tracking  
action_timestamp TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,  
transaction_id BIGINT DEFAULT txid_current(),  
  
-- Optional fields  
statement_only TEXT,  
additional_info JSONB  
);  
-- Strategic indexes for common query patterns  
CREATE INDEX idx_logged_actions_timestamp  
ON audit.logged_actions(action_timestamp DESC);  
  
CREATE INDEX idx_logged_actions_table  
ON audit.logged_actions(schema_name, table_name);  
  
CREATE INDEX idx_logged_actions_user  
ON audit.logged_actions(user_name);  
-- GIN indexes for JSONB columns (PostgreSQL 17 optimized)  
CREATE INDEX idx_logged_actions_row_data  
ON audit.logged_actions USING gin(row_data);  
  
CREATE INDEX idx_logged_actions_changed_fields  
ON audit.logged_actions USING gin(changed_fields);  
-- Grant permissions  
GRANT SELECT, INSERT ON audit.logged_actions TO app_user;  
GRANT USAGE, SELECT ON SEQUENCE audit.logged_actions_event_id_seq TO app_user;  
COMMENT ON TABLE audit.logged_actions IS  
'Complete audit trail capturing who, what, when, and why for all tracked operations';
```

## Audit Trigger Function
```
CREATE OR REPLACE FUNCTION audit.if_modified_func()  
RETURNS TRIGGER  
LANGUAGE plpgsql  
SECURITY DEFINER  
SET search_path = pg_catalog, public, audit  
AS $function$  
DECLARE  
v_user_name TEXT;  
v_application_name TEXT;  
v_client_address INET;  
v_old_data JSONB;  
v_new_data JSONB;  
v_changed_fields JSONB;  
BEGIN  
-- Safely capture session information  
BEGIN  
v_user_name := session_user::TEXT;  
v_application_name := current_setting('application_name', TRUE);  
v_client_address := inet_client_addr();  
EXCEPTION WHEN OTHERS THEN  
v_user_name := 'unknown';  
v_application_name := 'unknown';  
v_client_address := NULL;  
END;  
  
-- Prepare data based on operation type  
IF (TG_OP = 'DELETE') THEN  
v_old_data := to_jsonb(OLD);  
v_new_data := NULL;  
v_changed_fields := NULL;  
  
ELSIF (TG_OP = 'INSERT') THEN  
v_old_data := NULL;  
v_new_data := to_jsonb(NEW);  
v_changed_fields := v_new_data;  
  
ELSIF (TG_OP = 'UPDATE') THEN  
v_old_data := to_jsonb(OLD);  
v_new_data := to_jsonb(NEW);  
  
-- Calculate only changed fields (performance optimization!)  
SELECT jsonb_object_agg(key, value)  
INTO v_changed_fields  
FROM (  
SELECT key, value  
FROM jsonb_each(v_new_data)  
WHERE v_new_data->>key IS DISTINCT FROM v_old_data->>key  
) AS changed;  
  
-- Skip if nothing actually changed  
IF v_changed_fields IS NULL OR v_changed_fields = '{}'::jsonb THEN  
RETURN NEW;  
END IF;  
END IF;  
  
-- Insert audit record with error handling  
BEGIN  
INSERT INTO audit.logged_actions (  
schema_name, table_name, user_name, application_name,  
client_address, action_type, row_data, changed_fields,  
action_timestamp, transaction_id, statement_only  
) VALUES (  
TG_TABLE_SCHEMA, TG_TABLE_NAME, v_user_name, v_application_name,  
v_client_address, TG_OP, v_old_data, v_changed_fields,  
CURRENT_TIMESTAMP, txid_current(), current_query()  
);  
EXCEPTION WHEN OTHERS THEN  
-- Log error but don't fail the main operation  
RAISE WARNING 'Audit log insertion failed: %', SQLERRM;  
END;  
  
-- Return appropriate record  
IF (TG_OP = 'DELETE') THEN  
RETURN OLD;  
ELSE  
RETURN NEW;  
END IF;  
  
EXCEPTION WHEN OTHERS THEN  
-- Catastrophic failure handler  
RAISE WARNING 'Audit trigger failed: %', SQLERRM;  
IF (TG_OP = 'DELETE') THEN RETURN OLD;  
ELSE RETURN NEW;  
END IF;  
END;  
$function$;  
  
COMMENT ON FUNCTION audit.if_modified_func() IS  
'Production-ready audit trigger capturing all data changes with complete error handling';
```

Don't include sensitive columns:
```
-- In the trigger function, add:  
v_old_data := to_jsonb(OLD) - 'password_hash' - 'reset_token';  
v_new_data := to_jsonb(NEW) - 'password_hash' - 'reset_token';
```[Let’s Build Production-Ready Audit Logs in PostgreSQL | by Sehban Alam | Medium](https://medium.com/@sehban.alam/lets-build-production-ready-audit-logs-in-postgresql-7125481713d8)