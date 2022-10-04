## Non-overlapped Implication
* The non-overlapped implication is denoted by the symbol |=>.
* If there is a match on the antecedent, then the consequent expression is evaluated in the next clock cycle.
* Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high on the next clock edge.


`example`
`property p;
  @(posedge clk) a |=> b;
endproperty
a: assert property(p);`
