# Architecture

This document serves as a high-level illustration of the major \
components of congregation, and a helpful guide to anyone looking \
to contribute to the project. \

The following modules are the major parts of the system, which will \
be described in more detail below: 
- lang
- dag
- comp
- part
- codegen
- dispatch
- assemble



## lang 
(`congregation/lang/*`)

Lang is a SQL-like frontend which is the user-facing component of \
congregation. It contains all the relational functions that a user \
is able to use to build workflows. For documentation regarding particular \
queries, refer to the [[Queries]] page.

## dag
(`congregation/dag/*`)
    
This module is invoked by the frontend, in order to construct the directed \
acyclic graph (dag) which is ingested by the compiler. It contains both \
the high-level *Dag* class, and the various *Node* classes that can be composed \
to form a *Dag* object. For example, consider the following workflow:

```python
from congregation import create_column, lang

a = create_column("a", "INTEGER")
b = create_column("b", "INTEGER")
c = create_column("c", "INTEGER")

d = create_column("d", "INTEGER")
e = create_column("e", "INTEGER")
f = create_column("f", "INTEGER")

g = create_column("g", "INTEGER")
h = create_column("h", "INTEGER")
i = create_column("i", "INTEGER")

rel_one = lang.create("in1", [a, b, c], {1})
rel_two = lang.create("in2", [d, e, f], {2})
rel_three = lang.create("in3", [g, h, i], {3})

cc = lang.concat([rel_one, rel_two, rel_three], "cc")
agg = lang.aggregate(cc, "agg", ["b"], "a", "sum")
mult = lang.multiply(agg, "mult", "a", [7])

lang.collect(mult, {1, 2, 3})
```

Here we have 3 input datasets `rel_one`, `rel_two`, and `rel_three`, owned \
by parties `1`, `2`, and `3`, respectively. First, the three datasets are \
vertically concatenated. Then, a sum aggregation over column `a` and keyed \
on column `b` is applied, followed by a multiplication of the values in column \
`a` by the a scalar (`7`) before being returned to the input parties. From this \
sequence of operations, congregation would construct the following Dag:
  
![DAG](images/dag0.png)

Each node in this Dag represents an operation to be applied on an input relation, \
and each vertex corresponds to some output relation. Thus, the vertices are tagged \
according to the relation names passed to the operations in the code above.

## comp
(`congregation/comp/*`)

Congregation determines which optimizations are possible for a given workflow \
by reasoning about the structure of it's corresponding Dag. 


## part


## codegen


## dispatch


## assemble