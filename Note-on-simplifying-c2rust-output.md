## `as`-chains

In c2rust output code like

```rs
is_trait = (actual.is_infinite() && actual < 0 as UNITY_FLOAT) as ::core::ffi::c_int as UNITY_INT;
```

it's tempting to want to omit some of the `as` casts.

- Casts of numeric literals `LIT as T` are redundant when `T` is an integer type but if `T` expands to `f32` or `f64`, the literal must grow a suffix.
- In `(_ CMP_BINOP _) as T1 as T2` the inner cast `as T1` is redundant except when `T2` is a float type.
