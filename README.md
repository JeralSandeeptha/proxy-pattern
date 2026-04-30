# Proxy Pattern

Allows to proxy / works as a middile man for the real object / service

```mermaid
classDiagram

%% Interface
class IUserImpl {
    <<interface>>
    +createUser() void
}

%% Concrete Implementation
class UserImpl {
    +createUser() void
}

%% Proxy Class
class UserImplProxy {
    -userImpl: IUserImpl
    +UserImplProxy(userImpl: IUserImpl)
    +createUser() void
}

%% Client
class Client {
    const userService = new UserImplProxy(new UserImpl());
    userService.createUser();
}

%% Relationships
IUserImpl <|.. UserImpl
IUserImpl <|.. UserImplProxy
Client --> IUserImpl : uses
UserImplProxy --> UserImpl : has-a (design)
```
