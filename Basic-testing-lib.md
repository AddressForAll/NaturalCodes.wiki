## The Lib

```sql
DROP SCHEMA natcod CASCADE;
CREATE SCHEMA natcod; -- Natural Codes, by https://osm.codes/_foundations/art1.pdf

-- -- CONVERT:

CREATE FUNCTION natcod.hb_to_varbit(x bigint) RETURNS varbit as $f$  -- hb_decode
  SELECT substring( x_bin from 1+position(B'1' in x_bin) )
  FROM (select x::bit(64)) t(x_bin)
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION natcod.hb_to_varbit
  IS 'Converts Bigint, representing hidden-bit (hb) Natural Code, into varbit.'
;

CREATE FUNCTION natcod.varbit_to_hb(x varbit) RETURNS bigint as $f$  -- hb_encode
  SELECT overlay( 0::bigint::bit(64) PLACING ('b1' || x) FROM 64-length(x) )::bigint
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION natcod.varbit_to_hb
  IS 'Converts varbit into a Bigint representing hidden-bit (hb) Natural Code.'
;

CREATE FUNCTION natcod.strbit_to_varbit(b text, p_len int DEFAULT null) RETURNS varbit AS $f$
   SELECT CASE WHEN p_len>0 THEN  lpad(b, p_len, '0')::varbit ELSE  b::varbit  END
$f$  LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION natcod.bitlen_of(x bigint) RETURNS int as $f$
  SELECT 64-position(B'1' in x::bit(64))  -- or floor(log(2.0,hb::numeric))
$f$ LANGUAGE SQL IMMUTABLE;

-- -- GENERATE SERIES:

CREATE FUNCTION natcod.generatep_hb_series(bit_len int) RETURNS setof bigint as $f$
  SELECT i::bigint | maxval as x
  FROM (SELECT (2^bit_len)::bigint) t(maxval),
       LATERAL generate_series(0,maxval-1) s(i)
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


## Some Tests
See also the  [old tests](https://github.com/ppKrauss/SizedBigInt/wiki/SQL-tests).

```sql
-- Lists Natural Codes by bitstring-order and numeric-order:
SELECT natcod.hbig_to_vbit(hb) AS bitstring, hb, hb::bit(64) AS hb_bin
FROM natcod.generate_hb_series(5) t(hb) order by 1
;
SELECT natcod.hbig_to_vbit(hb) AS bitstring, hb, hb::bit(64) AS hb_bin
FROM natcod.generate_hb_series(5) t(hb) order by 2
;
-- Lists Natural Codes enconded into "Bigint with Hidden Bit" (the "hb" format)
SELECT hb::bit(64) as hb_bin, hb FROM natcod.generate_hb_series(5) t(hb)
;
-- Same list, but testing logarithm and bitposition inference for bit-length
SELECT floor(log(2.0,hb::numeric)) as hb_len_bylog, natcod.bitlen_of(hb) as hb_len,  hb::bit(64) as hb_bin
FROM natcod.generate_hb_series(5) t(hb)
;
-- Lists Natural Codes by bitstring-order, using bigger list:
SELECT natcod.hbig_to_vbit(hb) AS bitstring,
       hb, hb=natcod.varbit_to_hb(natcod.hbig_to_vbit(hb)) AS is_true,
       hb::bit(64) AS hb_bin
FROM natcod.generate_hb_series(12) t(hb) order by 1
;
```

## Benchmarks and decisions

Not use the `log(2,numeric)` function, the `position()` function is \~25 times faster.
```sql
EXPLAIN ANALYSE SELECT 64-position(B'1' in i::bit(64))  as len FROM generate_series(1::bigint,100000::bigint,10) s(i)
; -- Execution Time: 7.550 ms
EXPLAIN ANALYSE SELECT floor(log(2.0,i::numeric)) as len FROM generate_series(1::bigint,100000::bigint,10) s(i)
; -- Execution Time: 187.747 ms
```

For "hb encode", prefered `overlay()` function, instead to rotate, but not significative gain.
```sql
CREATE TABLE natcod.tmp_bench1 AS
  SELECT hb, natcod.hbig_to_vbit(hb) AS bitstring FROM natcod.generate_hb_series(12) t(hb) order by 1
;

EXPLAIN ANALYSE SELECT (  (b'0'::bit(64) || bitstring) << length(bitstring)   )::bit(64)::bigint  FROM natcod.tmp_bench1
; -- Execution Time: 5.402 ms
EXPLAIN ANALYSE SELECT overlay( 0::bigint::bit(64) PLACING ('b1' || bitstring) FROM 64-length(bitstring) )::bigint FROM natcod.tmp_bench1
; -- Execution Time: 2.424 ms
```
