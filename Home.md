Welcome to the NFA-to-DFA wiki!  
Algorithm:  
Q={q0},q0={nq0},F=∅  
while q∈Q∧¬marked(q)  
   mark(q)  
   foreach c∈Σ  
      q′=move(q,c)  
      if (q′∉Q)  
         Q={q′}∪Q  
      δ(q,c)=q′  
foreach q∈Q  
   if (q contains a final state in NA)  
      F={q}∪F  