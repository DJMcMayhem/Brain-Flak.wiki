## Top Swap
Swaps the top two elements in place

### With switch

    ({}<({}<>)>)<>({}<>)

### Without switch

    (({}({}))[({}[{}])])

(This example was found independently by stack exchange user [Riley](http://codegolf.stackexchange.com/users/57100/riley))

### Roll

Put the top element at the bottom of the stack

    ({}<(([])<{{}({}<>)<>([])}{}<>>)<>>)<>{({}[()]<({}<>)<>>)}{}<>

### Reverse Roll

Put the bottom element on the top of the stack

    (([][()])<{({}[()]<({}<>)<>>)}{}<>>)<>({}<<>{({}[()]<({}<>)<>>)}{}<>>)

## Stack Reverse
Reverses the stack down to a depth of `n`

    (n){((({}[()])<{({}[()]<({}<({}<>)<>>)>)}{}>)<{({}[()]<<>({}<>)>)}{}>)}{}