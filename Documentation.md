### Expr
Expressions are of two types;
- Sym (Symbol): ` x ` ` y ` ` pi ` 
- Fun (Functions): `pair(a, b)` `swap(pair(a, b))`

### Rule
Rule describes the transformation of left expression to right expression
``` soq
<rule_name:[0a-zA-Z]> WALRUS_OPERATOR <left_expr:Expr> = <right_expr:Expr>
```

Examples;
``` soq
swapPair := swap(pair(a, b)) = pair(b, a)
limit := lim(x, a, f(x)) = f(a)
```