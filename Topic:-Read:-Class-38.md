Read
async actions
redux thunk
suspense (alpha/beta)

thunk is a fn() that is the result of another fn() call

it allows react/redux to parse things asynchronously

there are two crucial moments when you call an async API: the moment you call & the moment when you receive a response

The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.

