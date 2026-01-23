CREATE OR REPLACE FUNCTION log_customers_trigger()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO customers_log (
            customer_id,
            operation,
            old_data,
            new_data,
            changed_by
        )
        VALUES (
            NEW.id,
            TG_OP,
            NULL,
            to_jsonb(NEW),
            current_user
        );
        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO customers_log (
            customer_id,
            operation,
            old_data,
            new_data,
            changed_by
        )
        VALUES (
            NEW.id,
            TG_OP,
            to_jsonb(OLD),
            to_jsonb(NEW),
            current_user
        );
        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO customers_log (
            customer_id,
            operation,
            old_data,
            new_data,
            changed_by
        )
        VALUES (
            OLD.id,
            TG_OP,
            to_jsonb(OLD),
            NULL,
            current_user
        );
        RETURN OLD;
    END IF;
END;
$$;

CREATE TRIGGER trg_customers_log
AFTER INSERT OR UPDATE OR DELETE
ON customers
FOR EACH ROW
EXECUTE FUNCTION log_customers_trigger();
