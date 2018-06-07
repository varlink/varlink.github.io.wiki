- ### C
  - unix:foo;mode=0666 - ignore unknown values

- ### Future
  - `upgrade` the connection to a foreign protocol

```go
# Machine Information Interface
# interface org.varlink.machine

# Get information about this machine, a list of all its
# interfaces and nested machines.
method GetInfo() -> (
  vendor: string,
  product: string,
  version: string,
  url: string,
  interfaces: []string,
  machines: []string
)

# Resolve an interface name to a varlink address
method ResolveInterface(name: string) -> (address: string)

# Resolve a machine name to a varlink address
method ResolveMachine(name: string) -> (address: string)

error NotFound (name: string)
```