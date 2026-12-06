## Decision Rationales

- Shared package. Why a monorepo and a shared Zod/DTO package?
    - To maintain parity between data passed between client / server interactions
    - Catching schema drift before runtime (improper typing of DTOs -> compiltime error)
    - Tradeoff -> extra work maintaining another package
- Turborepo monorepo
    - configure server/client/shared workspaces
    - configure turbo repo build commands -> delegates building to workspaces
- Docker
    - build stages to take advantage of layer caching
        - base: 
            - setup workspace
        - install: 
            - copy client/server & shared dependency lists
            - install dependencies
        - build:
            - copy dependencies & source code
            - build
        - runtime:
            - copy built dist files & run
            - client: serve static built dist files with nginx
    - dockerfile for building client, server
        - client & server use shared as dependency
    - docker compose to link client, server, redis, postgres db
        - server depends on postgres db & redis
- Socket vs route for ticket moves & receiving board updates from server
    - High frequency plus the UI can proceed optimistically on board updates
    - Create, edit and delete go over REST and then broadcast -> Create/Edit/Delete is not data loss toleratant and require strict delivery guarantees
- Controller layering "Don't add layers for no reason"
    - layers: router -> controller -> service -> query
    - Router: maps routes and attaches middleware (auth, request shape/type validation, e.g. userId is a string)
    - Controller: performs semantic validation (e.g. userId is UUID), extracts inputs, calls the service, sends the HTTP response, and triggers any real-time updates
    - Service: business logic (rules and data manipulation)
    - Query: db queries
- Fractional Indexing vs Integers
    - Integers: cost is updating all subsequent entries
    - Fractional indexing: cost is computing new order using previous & next order
- Presence tracking
    - on join room, store user id & name
    - on join room, list of viewers in current room sent to user
    - on new user joining current room, updated list of viewers emited to all users in room
- Rate limiting
    - IP & username rate limiting
    - Consumes points on login failure
    - Stores points on Redis
- Optimistic update and rollback
    - on ticket move send to server
    - modify board state with ticket moved to new position
    - success: invalidate query onSettled to retrieve updated state
    - failure: invalidate query onSettled to retrieve old state, display error message
- Error pipeline
    - client handling server error:
        1. resolve error
            - parse error with union of known errors from shared folder
            - parse success: re-throw error from client (so we can use instanceOf on the error)
            - parse failure: throw generic error
        2. generic error handler
            - redirect to login on auth error, toast various messages on other errors
        3. api client resolves error on server error -> api client consumer can choose how to handle error
- what would you do differently?
    - External drag library
        - Native HTML5 drag. onDragEnd doesn't fire if the component unmounts mid-drag. "Use custom drag next time" is a fine answer, but have the reason ready.
    - Implement token expiry
    - Separate board metadata endpoint
    - Concurrent moves. Two users drop tickets in the same slot at the same time
        - could end up with two of the same order when using fractional indexing
        - solution:
            - make order unique for each section
            - one of the users will receive an error for their move

## Neat Bugs

- Database Prisma migration desync
    - Developing on local DB and testing on docker container DB instance causes migration drift
    - On docker compose server startup, execute prisma migration deploy to ensure DB sync
- Instanceof does not work on data received server!
    - Network serialization (JSON) strips prototype chains
    - Instanceof works by checking of our objects prototype is the same instance as the constructors
        - Object.getPrototypeOf(obj) === Constructor.prototype
- Infinitely joining room
    - Root cause: Forgot to use useCallback on joinRoom function
    - everytime a state updates, joinRoom is recreated
    - joinRoom is called again each time it is recreated
- Debugging circular import with vite --debug hmr
- Repeated auth check on every window refocus
    - Login page checks if user is logged in already by checking if token exists & calling /me
    - Tanstack refires on window refocus by default
    - Result: Loading animation displayed while auth checking displayed on every window refocus
    - Solution: create new query which doesnt refire on refocus for auth checking

## Learning Outcomes

#### Overarching

- Solidify TypeScript Prisma Zod shared workflow
    - Shared defines:
        - Socket events
        - DTO schema shape
        - Request body schema for each route
        - Response schema for each route
        - Errors
    - Server:
        - Define data shape in prisma schema
        - Imports DTO, Request, Response schemas to serve data
    - Client:
        - Imports Request, Response schemas to validate data & request bodies
    - Think about what data is needed to make client side calculations easier & server side calcualtions easier
- deployment process
    - Frontend (easy)
    - Redis & DB (easy)
    - Backend (HARD) -> setup server
        - Configure OAuth URIs
        - Configure frontend & backend URI values

#### Backend

- Prisma indexing
    - foreign keys not indexed by default
    - indexing based on actual query patterns, not defensively on every column
- Prisma nested create
- Solidify TypeScript data return workflow
    - DB object in Prisma Schema - Type name: Base
    - Query object with extras - Type name: BaseWithExtras
        - Query using custom reusable selects w/ Prisma Validator
        - Create intermediate types w/ Prisma GetPayload
    - Manipulate data, do logic with data, etc.
    - Map BaseWithExtras to dto & send to user - Type name: BaseDto or BaseWithExtrasDto
- Socket event vs Route
    - Does this need to happen many times per second/minute during normal use?
    - Can the UI reasonably proceed optimistically without waiting for confirmation?
- Solidify [router -> controller -> service -> query] architecture
    - If service logic in minimal, just directly call query from controller
        - Don't add extra layers to navigate for no reason
- One Prisma query does not necessarily equal One SQL query
- Prisma sorting -> PSQL uses local collation -> sorting string keys does not work as expect in JS
    - solution: manually edit SQL field to sort as expected (see prisma migration files)
- Docker & Docker compose
    - Writing dockerfile, docker-compose.yaml, .dockerignore, .env.docker
    - Containerizing PostgreSQL database, Node.js server, Vite ReactJs client
    - Composing above 3 ^
    - Multi stage builds to utilize layer caching
    - NGINX to serve client static files & use smaller base image
    - Workflow:
        - Develop on local
        - Periodically check everything works on container
- Prisma update input
    - Prisma generates a fully-optional "update input" type for every model
    - Simplifies typing the edit object
- Setup local Redis instance
    - SSH into redis cli to view keys and values
    - Tested local installation & redis docker image
- Rate limiting
    - Using [rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible) & Redis
    - Only consume points on auth failure
    - Reset points on auth success
- Horizontal Scaling (untested)
    - Sessions: redis + [connect-redis](https://github.com/tj/connect-redis) + express-session
    - SocketIO: redis + [@socketio/redis-adapter](https://socket.io/docs/v4/redis-adapter/)

#### Frontend

- Background image component w/ fixed positioning
- React Query (TanStack Query)
    - Query client setup + defaults, useQuery, useMutation, query/cache invalidation
    - Each query must have a unique queryKey (else bugs!)
    - Triggering refresh on mutation by invalidating query key
    - Capturing & handling errors (by toasting) in queryClient using queryCache & mutationCache
- Solidify request pipeline
    - Hook uses TanStack to make request using our resource retrieval function -> resource retrieval function calls base api request function
    - On error, API request function uses resolveError to throw error returned by server -> resolved error is caught by useQuery so we can narrow the error using instanceof & handle
- Extracting component logic into hook to separate logic and UI
- Sonner toast library
- Typing socket.io-client
- Outlet contexts
- Extract typed env variables using vite-env.d.ts
- Handle OAuth login client side
- Dark & Light mode themeing with css variables & tailwind utilities
- Working with native drag
    - onDragEnd doesn't fire if component is unmounted during drag...
    - Use custom drag next time

## Improvements

- assignedTo -> assigneeId
- set token to proper expire time
- default board
    - extract default board settings
    - generate orders from fractional-indexing
- empty payload 500 error expected?

- UI
    - dont let modal handle title -> delegate to children
- Socket Response Type is incorrect
    - should be SocketErrorResponse | SocketSuccessResponse & { data }
    - I wrote SocketErrorResponse | SocketSuccessResponse | SocketSuccessResponse & { data }
- Implement get board meta data & get board data
    - can update only metadata
    - when updating board metadata, need to fetch /board/:boardId which also fetches data unnecessarily
- Type controller response in controller param definition
- Unique identifier for display name
- Replace native drag with drag package
    - native onDragEnd is finicky and does not always fire
    - results in drag state & animation cleanup errors

- collaborators -> rename to potentialAssignees
