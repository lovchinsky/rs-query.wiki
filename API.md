### createQuery
The `createQuery` function serves as the core of rs-query. This function creates a module that encapsulates all the logic needed for a particular query. It provides a set of actions, selectors, a reducer, and a saga, all specifically tailored to manage and interact with the state of a given API query.

#### Options:

**`queryName`** `string` (Required): A string that uniquely identifies the query module.

**`queryFn`** `(args: A) => D | Promise<D> | Generator<any, D, any>` (Required): A function responsible for executing the data-fetching logic. The function can be a Promise, a generator function, or any function that receives `args` from action and returns data synchronously or asynchronously.

**`staleTime`** `number | ((action: InitiateAction<A, D, E, N>) => number)` (Optional): Specifies the time (in milliseconds) after which the fetched data is considered stale and may be refetched. This can be a constant number or a function that returns a number. Defaults to `0` 

**`cacheTime`** `number | ((action: UnsubscribeAction<A, D, E, N>) => number)` (Optional): Determines the time (in milliseconds) that unused cache data remains in memory. After this time, the unused cache data will be garbage collected. Defaults to `1 * 60 * 1000` (1 minute) 

**`revalidateTime`** `number | ((fulfilledAction?: FulfilledAction<A, D, E, N>, rejectedAction?: RejectedAction<A, D, E, N>) => number)` (Optional): The time (in milliseconds) after which the data will be re-fetched. This can be useful for keeping data up-to-date without manual intervention.

**`createSelectors`** `(selectors: QuerySelectors<A, D, E>) => Record<string, (state: any, ...args: any[]) => any>` (Optional): A function that takes the default selectors and allows you to extend them with your custom selectors.

**`createSelectorCreators`** `(selectors: QuerySelectors<A, D, E>) => Record<string, () => (state: any, ...args: any[]) => any>` (Optional): A function that takes the default selectors and allows you to extend the default selector creators with your custom.

**`createCaseReducerMap`** `(builder: CaseReducerMapBuilder<QueryStateMap<D, E>>) => void` (Optional): This function receives a builder function that allows you to define additional case reducers that will be used in the Redux slice for the query.

#### Returns:

The `createQuery` function returns an object with the following keys:

**`queryName`** The name of the query.

**`actions`** A set of action creators for manipulating query state.

**`reducer`** A Redux reducer for managing the query state.

**`saga`** A Redux Saga for managing side-effects.

**`selectors`** A set of default and custom selectors for reading query state.

**`selectorCreators`** A set of default and custom selector creators for reading query state.
