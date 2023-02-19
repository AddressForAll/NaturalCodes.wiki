```sql
DROP SCHEMA natcod CASCADE;
CREATE SCHEMA natcod;

CREATE FUNCTION natcod.generatep_hb_series(bit_len int) RETURNS setof bigint as $f$
  SELECT i::bigint | (2^bit_len)::bigint as x
  FROM generate_series(0,(2^bit_len)::bigint-1) s(i);
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION natcod.generatep_hb_series
  IS 'Obtain a sequency of hidden-bit Natural Codes P set (fixed length), from zero to 2^bit_len-1.'
;

CREATE FUNCTION natcod.generate_hb_series(bit_len int) RETURNS setof bigint as $f$
-- See optimized at https://stackoverflow.com/q/75503880/287948
DECLARE
  s text;
BEGIN
  s := 'SELECT * FROM natcod.generatep_hb_series(1)';
  FOR i IN 2..bit_len LOOP
    s := s || ' UNION ALL  SELECT * FROM natcod.generatep_hb_series('|| i::text ||')';
  END LOOP;
  RETURN QUERY EXECUTE s;
END;
$f$ LANGUAGE PLpgSQL IMMUTABLE;
```