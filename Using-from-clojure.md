If you are using Fressian from Clojure, you are likely to want a few niceties:

* Canonical wire representations for Clojure types.
* Installed handlers for those canonical representations
* Read handlers that make persistent data structures out of e.g. maps.
* Function entry points for convenience (instead of constructing Java objects).

The Fressian test suite is written in Clojure, and includes such [niceties](https://github.com/Datomic/fressian/blob/master/test/org/fressian/api.clj). These should probably be broken out into their own library, but for now you can use them as a starting point if you are consuming Fressian from Clojure.
