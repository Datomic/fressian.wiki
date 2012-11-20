Fressian is inspired by [Hessian](http://hessian.caucho.com/), but it also differs from Hessian in these ways:

* conveys values, not 'objects'
* does not conflate value and identity
* does not support circular references etc
* supports conveyance of internal and external identities
* as different value caching rules: explicit caching of anything
* supports more base types
* uses different encoding, but follows same strategy of bytecode protocol
* accepts more generic int length specifiers and gives more codes to explicit int values