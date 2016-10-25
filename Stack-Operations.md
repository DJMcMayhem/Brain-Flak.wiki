##Top Swap
Swaps the top two elements in place

*Proven Optimal*

###With switch

    ({}<({}<>)>)<>({}<>)

###Without switch

    (({}({}))[({}[{}])])

(This example was found independently by stack exchange user [Riley](http://codegolf.stackexchange.com/users/57100/riley))

##Stack Reverse
Reverses the stack down to a depth of `n`

    (n){((({}[()])<{({}[()]<({}<({}<>)<>>)>)}{}>)<{({}[()]<<>({}<>)>)}{}>)}{}