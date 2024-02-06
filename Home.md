# Explanations
Some thing that I used to asked myself. This way I can remind myself.

### Where to put logic?

The logic or domain is in internal/pkg, in this setup it's internal/app. There I can specify Storage Interfaces.
If it's not domain than just put outside internal. HTTP Handler as example it's placed outside, in api/. 

By having storage interfaces, I think I shouldn't worry about changing database again.

### Why a lot of models?

Single model for everything is simple I thought, but as I tried it multiple times now I know. When starting with
single model usually it feels good and fast to develop, but as we pause then we develop again, the code become
magical, and it's harder to trace what tag is for what thing (in struct I mean).

So then I use struct mapping for each layer instead. The infra has its own model as domain does.
You're repeating yourself then? Yes but just read [this blog post](https://threedots.tech/post/things-to-know-about-dry/).
I was in that situation.
At least we're using code generation, which In practice I just created model for domain, and the rest is done using code generation.
api/ and graph/ is generated from schema, mysql model is generated using [go-jet](//github.com/go-jet/jet)
