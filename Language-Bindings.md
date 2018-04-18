# Existing language bindings
* [python](https://github.com/varlink/python)
* [go](https://github.com/varlink/go)
* [rust](https://github.com/varlink/rust)
* [C](https://github.com/varlink/libvarlink)

# How to test new language bindings

Checkout the python varlink git repo:
```
$ git clone https://github.com/varlink/python.git
$ cd python
$ cat tests/org.varlink.certification.varlink
```
Write a varlink client for org.varlink.certification calling the methods:

```Start(), Test01(), Test02(…), …, Testxx(…), End()```

The return value of the previous call should be the argument of the next call.
See the example clients in [python](https://github.com/varlink/python/blob/master/varlink/tests/test_certification.py) or [rust](https://github.com/varlink/rust/blob/master/examples/varlink-certification/src/main.rs#L216-L259)

Then you test your client against the python varlink server:

```
$ PYTHONPATH=$(pwd) python3 ./varlink/tests/test_certification.py --varlink=tcp:127.0.0.1:12345
```

which now listens on 127.0.0.1:12345.

Next you write a varlink server providing the org.varlink.certification service like the python service.
Now run your client against it and run well known clients like python or rust
from https://github.com/varlink/ against your server. If all works out, then
your new language bindings should be varlink certified.

```markdown
[<img src="https://raw.githubusercontent.com/wiki/varlink/documentation/images/varlink-certified.png" alt="varlink-certified" width="240" height="73">](https://raw.githubusercontent.com/wiki/varlink/documentation/images/varlink-certified.png)
```

[<img src="https://raw.githubusercontent.com/wiki/varlink/documentation/images/varlink-certified.png" alt="varlink-certified" width="240" height="73">](https://raw.githubusercontent.com/wiki/varlink/documentation/images/varlink-certified.png)