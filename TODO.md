- ### C
  - unix:foo;mode=0666 - ignore unknown values

- ### Future
  - `upgrade` the connection to a foreign protocol

```go
# Interface to resolve reverse-domain interface names to
# service adresses
interface org.varlink.machine

# Get a list of all interfaces, nested machines and information
# about the machines's identity.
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