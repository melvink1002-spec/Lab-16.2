1. The Over-fetching Problem: 

In the context of a REST API, "over-fetching" happens when an endpoint returns more data than you need. For example, a /username endpoint might return all details about the user such as email, age, and address, and more, even if the frontend only needs a username. On the other hand, "Under-fetching" occurs when a single endpoint doesn't provide enough data. This forces you to make multiple requests. For example, fetching a user, then their posts, then their comments separately. These issues increase complexity on the frontend.

GraphQL's query language inherently solves both of these problems by helping you request exactly what fields you need in a single query, even across related data. Instead of having you make multiple requests, or getting more data than you need, GraphQL fetches data in one precise request, which improves performance.

2. Endpoint and Schema Philosophy:

The endpoint structure of a typical REST API has multiple endpoints that each represent a resource. For exmaple, /users, /posts, /comments and so on. 

On the other hand, a GraphQL uses a single endpoint with a schema that defines all available data. GraphQL's strongly-typed schema benefits frontend developers by reducing bugs and speeding up development.

3. Caching and Complexity:

Caching is simpler in REST compared to GraphQL because each endpoint corresponds to a specific resource and URL. HTTP caching can easily store and reuse responses. 

On the other hand, caching is more complex in GraphQL because all requests go through a single endpoint, and each query can be different. The server can't rely on URL-based caching alone, and responses change depending on the query shape. These factors increase complexity in the backend.

A use case where flexibility of GraphQL might outweigh its caching complexity is a social media dashboard. In this case, the ability to fetch the required data in one request can improve user experience.