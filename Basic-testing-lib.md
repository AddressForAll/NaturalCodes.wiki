## The Lib

Install with
```sh
psql postgres://postgres@localhost/test < NaturalCodes/src/step01def-lib_NatCod.sql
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
       hb, hb=natcod.vbit_to_hbig(natcod.hbig_to_vbit(hb)) AS is_true,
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
  SELECT row_number() as ord, hb, natcod.hbig_to_vbit(hb) AS vbit
  FROM natcod.generate_hb_series(14) t(hb) order by 2-- use series of 12, 14 or 16
;

EXPLAIN ANALYSE SELECT (  (b'0'::bit(64) || vbit) << length(vbit)   )::bit(64)::bigint  FROM natcod.tmp_bench1
; -- Execution Time: 5.402 ms;   Execution Time: 36.074 ms
EXPLAIN ANALYSE SELECT overlay( 0::bigint::bit(64) PLACING ('b1' || vbit) FROM 64-length(vbit) )::bigint FROM natcod.tmp_bench1
; -- Execution Time: 2.424 ms;   Execution Time: 29.182 ms

-- Visual tests:
select *, natcod.vbit_to_baseh(vbit) as base4h, natcod.vbit_to_baseh(vbit,16) as base16h
from natcod.tmp_bench1 order by vbit
;

-- Testing translated order for base4h... Pending vbit_order(base_h) function and translation for base16h.
select * from (
  select *, lag(ord) OVER (order by translate(base4h,'GH23','-234')) as lg from (
     select *, natcod.vbit_to_baseh(vbit) as base4h, natcod.vbit_to_baseh(vbit,16) as base16h 
     from natcod.tmp_bench1
  ) t order by base4h, translate(base4h,'GH23','-234')
) tt WHERE 1!=(ord - lg);

DROP  TABLE natcod.tmp_bench1;
```

As decisões sobre ordem demandam também avaliação da ordem numérica. Se o atual alfabeto adere à ordem numérica então pode ser satisfatório.
Ideal todavia é a vbit_order. Um novo alfabeto pode garantir uma visualização de ordem mais natural, tal como ocorre com a base 4h.
