```
TypeCode ::= Int
           | UInt
           | Float
           | Handle // Wat?

Type (
    code : TypeCode, // Primitive type
    bits : Int,      // To support int8_t, int16_t, ...
    lanes : Int,     // SIMD width
    handle : Wat?    // Wat?
)

Expr ::= IntImm
       | UIntImm
       | FloatImm
       | StringImm
       | Cast
       | BinaryOpNode
       | CmpOpNode
       | And
       | Or
       | Not
       | Select
       | Load
       | Ramp
       | Broadcast
       | Let
       | Call
       | Variable
       | Shuffle

Stmt ::= LetStmt (var : Var, value : Expr, body : Stmt)
       | AttrStmt ??
       | AssertStmt
       | ProducerConsumerStmt
       | Store
       | Provide
       | Allocate
       | Free
       | Realize
       | Block
       | IfThenElse
       | Evaluate
       | For
       | Prefetch
```