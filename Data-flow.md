Data flow:

View(index.vue) -- (loads data from vuex store) --> Child components via parameters

Parameters are immutable, the child component must make a local copy of the parameter
and any changes should be submitted back to the store via "@change" event