## Non-overlapped Implication
* The non-overlapped implication is denoted by the symbol `|=>`.
* If there is a match on the antecedent, then the consequent expression is evaluated in the next clock cycle.
* Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high on the next clock edge.

**Syntax:-**  
`<Anteceden> |=> <Consequent>`

**Example :-**  
`property p;`  
`@(posedge clk) a |=>b;  `  
`endproperty  `  
`a: assert property( p );`  
 
![NOI](https://user-images.githubusercontent.com/113416660/194479830-28ba2119-5689-4dcd-8168-0a9997c03476.png)

### The implication with a fixed delay on the consequent
* Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high after 2 clock cycles.
* Fixed delay can be denoted as `##n` here n will specify the time.  

**Syntax:-**  
`<Anteceden> |-> ##<value> <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk) a |-> ##2 b;`  
`endproperty`  
`a: assert property(p);`  

![Fixed_delay](https://user-images.githubusercontent.com/113416660/194690924-c2068c21-e138-4561-8c4b-8e5648dfed9d.png)
  

### The implication with a sequence as an antecedent
* Below property checks that, if the sequence seq_1 is true on a given positive edge of the clock, then start checking the seq_2 (“d” should be low, 2 clock cycles after seq_1 is true).  

**Syntax:-**  
`<Sequence1> |-> <Sequence2>`  

**Example:-**  
`sequence seq_1; `  
`(a && b) ##1 c; `  
`endsequence `  

`sequence seq_2; `  
`##2 !d; `  
`endsequence `  

`property p;`  
 `@(posedge clk) seq_1 |-> seq_2; `  
`endpeoperty `  
`a: assert property(p);`  

### Timing windows in SVA Checkers
* Below property checks that, if signal “a” is high on a given positive clock edge, then within 1 to 3 clock cycles, the signal “b” should be high.  

**Syntax**  
`<Anteceden> |-> ##[1:<value>] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk)`  
`a |-> ##[1:3] b;`  
`endproperty`  
`a: assert property(p);`  

![Timing_windows](https://user-images.githubusercontent.com/113416660/194699792-4b945e11-4859-4cd6-a76e-e6ed94604225.png)  

### Overlapping timing window
* Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high in the same clock cycle or within 4 clock cycles.

**Syntax:-**  
`<Anteceden> |-> ##[0:<value>] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk) `  
`a |-> ##[0:4] b;`  
`endproperty`  
`a: assert property(p);`  

![Overlapping_timing_window](https://user-images.githubusercontent.com/113416660/194700106-4dc0af64-3d93-4abf-b0ce-c0f836036316.png)

### Indefinite timing window
- The upper limit of the timing window specified in the right-hand side can be defined with a “$” sign which implies that there is no upper bound for timing. This is called the “eventuality” operator. The checker will keep checking for a match until the end of the simulation.
*Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” will be high eventually starting from the next clock cycle.

**Syntax:-**  
`<Anteceden> |-> ##[1:$] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk)`  
`a |-> ##[1:$] b;`  
`endproperty`  
`a: assert property(p);`  
