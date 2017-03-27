*This page is currently incomplete*

This is a list of stack clean logical operators.  These operators assume two values on the top of the stack.

All these operations are Stack clean

## Unary logical operations

### Not

    ({}<(())>){((<{}{}>))}{}

## Binary logical operations

### And

    (({})){(<{}{}(({}))>)}{}({}<{}>)

### Nand

    (({})){(<{}{}(({}))>)}{}({}<{}(())>){((<{}{}>))}{}

### Or

    {(<({}<{}>)>)}{}

### Nor

    {(<({}<{}>)>)}{}({}<(())>){((<{}{}>))}{}

### Xor

    {{}({}<(())>){((<{}{}>))}}{}

### Xnor

    ({}<(())>){((<{}{}>))}{}{{}({}<(())>){((<{}{}>))}}{}