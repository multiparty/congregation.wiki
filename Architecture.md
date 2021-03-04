# Architecture

This document serves as a high-level illustration of the major \
components of congregation, and a helpful guide to anyone looking \
to contribute to the project. \

The system can be separated into the following modules: 


## Lang 
(`congregation/lang/*`)

Lang is a SQL-like frontend which is the user-facing component of \
congregation. It contains all the relational functions that a user \
is able to use to build workflows. For documentation regarding particular \
queries, refer to the [[Queries]] page.
    
- *DAG* (`congregation/dag/*`): The module which is invoked by the \
  frontend, in order to construct the directed acyclic graph (dag) \
  which is ingested by the compiler. DAG contains both the high-level \
  *Dag* class, and the various *node* classes that can be composed to \
  form a Dag object.
  
- *Comp* (`congregation/comp/*`): Congregation determines which \
  optimizations are possible by reasoning about the Dag that is \
  constructed by the set 