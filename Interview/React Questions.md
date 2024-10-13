### What is React and how you best describe it?

React is a JavaScript framework/library for building UIs, primarily focused on creating reusable UI components. It was developed and is maintained by Facebook. It allows us to build interactive and dynamic UI through components, which are self-contained and can be reused throughout the application.

### What is JSX? How it came into picture? What was before that in React?

### What is Virtual DOM and how is it used by React?

At its core, React utilizes a virtual DOM (Document Object Model) to efficiently update and render UI components. This helps in optimizing performance by updating only the parts of the actual DOM that have changed, rather than re-rendering the entire DOM. React follows a declarative approach, allowing developers to describe how the UI should look and behave in different states, and React takes care of updating the DOM accordingly.

#### Advantages and Disadvantages of Virtual DOM. How to handle the disadvantages

#### Better alternatives for React regards to virtual dom disadv

### Difference between Controlled and Uncontrolled inputs

### Common hooks used in React

#### Explain useState

<iframe width="560" height="315" src="https://www.youtube.com/embed/V9i3cGD-mts?si=0KG0aDSabDFZeg2T" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

State is data which can change with time or when user performs some action in the application. State can change from render to render.
useState is a hook that enables us to manipulate the state in an application.
useState hook provides two things, one is the value of the state and an updater function to update the value of the state.
It also accepts an optional value which is the initial value of the state.

```ts
const Component = () => {
	const [count, setCount] = useState(0);

	const increment = () => {
		setCount(count + 1);
	}

	const decrement = () => {
		setCount(count - 1);
	}

	// Rendering code
}
```

#### Explain useEffect

<iframe width="560" height="315" src="https://www.youtube.com/embed/-4XpG5_Lj_o?si=bAhHz6bWXad-YshD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

This hook is used to perform side effects in the application. Side effect in a sense that an action triggers some other action. Example, a button click triggers an increment in count.
It is called once when component gets mounted.
It contains three parts: the code that we want to run, an optional clean up function and a dependency array.
The clean up function gets executed before the body of the useEffect gets executed. This doesn't happen on component mount.
One of the use case of clean up function would be in the case when we have timeout functions, then we would need to clear the previous timeout functions before creating a new one when the dependency changes. Also used for unsubscribing to event listeners.

```ts
const Component = () => {
	const [count, setCount] = useState(0);

	useEffect(() => {
		// The code that we want to run
		console.log(count);

		// An optional clean up function
		return () => {
			console.log('clean up');
		}
	}, [count]); // Dependency array

	// Rendering code
	...
}
```

The console output of the above code would look like:

```
0
clean up
1
```

#### Explain useMemo

<iframe width="560" height="315" src="https://www.youtube.com/embed/vpE9I_eqHdM?si=2rZEOFHuP11QrsZr" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useMemo hook memoizes the given value and returns the memoized value until one of the dependency of useMemo changes.
If we use too many useMemo, it may cause some performance issue, because it maintains the two versions (memoized and the current version) of the function it accepts and compares both the versions at each render.

```ts
const initialItems = new Array(30_000_000).fill(0).map((_, i) => ({
	id: i,
	isSelected: i === 30_000_000
}));

const Component = () => {
	const [items] = useState(initialItems);

	// useMemo contains some expensive function
	const memoizedSelectedItem = useMemo(() => items.find((item) => item.isSelected), [items]);
}
```

#### Explain useCallback

<iframe width="560" height="315" src="https://www.youtube.com/embed/MxIPQZ64x0I?si=65417U30q47ZMI_q" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useCallback hook takes in the function as an input and returns a new function which stays same across the renders. It memoizes the function.
It also accepts a dependency array which causes the function inside useCallback hook to recompute.
Important point to note is that useCallback hook will freeze the function and all the variables and objects inside that function as well, so if we were to query a variable inside useCallback, we would get a frozen copy of that variable and not the updated one, hence we use the dependency array.

```ts
const Component = () => {
	// Function without callback
	// This will cause rerender of AnotherComponent
	const handleSearch = (text: string) => {
		console.log(text);
	}

	// This will cause rerender of AnotherComponent only when dependency changes
	const handleSearch = useCallback((text: string) => {
		// Some operation
		console.log(text);
	}, []); // Dependency array

	// Rendering code
	...
	<AnotherComponent onChange={handleSearch} />
}

interface AnotherComponentProps {
	onChange: (text: string) => void;
}

const AnotherComponent = ({onChange}: AnotherComponentProps) => {
	// Rendering code
	...
}

// Memoized component
export default memo(AnotherComponent);
```

#### Explain useContext

<iframe width="560" height="315" src="https://www.youtube.com/embed/HYKDUF8X3qI?si=B6BTBcAbWTOtf84G" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useContext hook enables us to store a state and access is globally through any component which is child of the context component. One of the use case for context state is light/dark mode.

```ts
// context.ts
const DashboardContext = createContext<User | undefined>(undefined);

// custom hook
const useUserContext = () => {
	const user = useContext(DashboardContext);

	if (user === undefined) {
		throw new Error("User context not provided in dashboard");
	}

	return user;
}

// component.ts
const Component = () => {
	const [user] = useState<User>({ name: 'Arihant' });

	return (
		<DashboardContext.Provider value={user}>
			<Dashboard />
		<DashboardContext.Provider />
	);
}

// dashboardchild.ts
const DashboardChildComponent = () => {
	const user = useUserContext();

	if (user === undefined) {
		throw new Exception
	}

	// Rendering code
}
```

#### Explain useRef

<iframe width="560" height="315" src="https://www.youtube.com/embed/42BkpGe8oxg?si=GBY-gu5U-k9kUful" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useRef hook is similar to useState in a sense that it can hold and mutate values. The biggest difference is that unlike useState, useRef doesn't trigger a re-render of the component when the value is updated. useRef's values are not used for rendering. Unlike useState, the updated value in useRef is reflected in the same render stack.
Another use case is to access properties of html elements.

```ts
const Component = () => {
	const [count, setCount] = useState(0);
	const countRef = useRef(0);

	const inputRef = useRef<HTMLInputElement | null>(null);

	const handleIncrement = () => {
		setCount(count + 1);
		countRef.current++;

		console.log(count); // prints 0
		console.log(countRef.current); // prints 1
	}

	useEffect(() => {
		inputRef.current?.focus();
	}, [])

	// Rendering code
	...
}
```

#### Explain useReducer

<iframe width="560" height="315" src="https://www.youtube.com/embed/rgp_iCVS8ys?si=zjLS3MZHyH5RoQS8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useReducer hook is similar to useState with extra capabilities. The main difference is that it creates a copy of the state and we work with that copy. Whenever an update to the state is made, it changes the state and returns a new copy of the state to work with. This maintains an immutability of the state. It is exactly similar to the state in Redux.

```ts
interface State {
	count: number;
	error: string | null;
}

interface Action {
	type: 'increment' | 'decrement';
}

const reducer = (state: State, action: Action) => {
	const { type } = action;

	switch(type) {
		case 'increment':
			const newCount = state.count + 1;
			const hasError = newCount > 5;
			return {
				...state,
				count: hasError ? state.count : newCount,
				error: hasError ? 'Maximum reached' : null
			};
		case 'decrement':
			const newCount = state.count - 1;
			const hasError = newCount < 0;
			return {
				...state,
				count: hasError ? state.count : newCount,
				error: hasError ? 'Minimum reached' : null
			};
		default:
			return state;
	}
}

const Component = () => {
	const [count, dispatch] = useReducer(reducer, { count: 0, error: null });

	// Rendering code
	...
}
```

#### Explain useImperativeHandle

<iframe width="560" height="315" src="https://www.youtube.com/embed/ndVIEMasBl8?si=wgOGcnX1vXGeHNI2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

There's a concept in React called as lifting a state up, which means placing the state at a place in the component where it is easily accessible. But, lifting the state up, may cause component to do too many things and we may violate the Single Responsibility Principle (SRP) design.
The useImperativeHandle hook exposes the states to the parent components eliminating the need to lift up the states.
The useImperativeHandle hook accepts two parameters, first is the ref of the parent component and second is the function which will give access to child states.
We use forwardRef to pass the ref from parent to child components.

```ts
// child.ts
const type CounterRef = {
	reset: () => void;
}

const CounterProps = {}

const Counter = (props: CounterProps, ref: Ref<CounterRef>) => {
	const [count, setCount] = useState(0);

	const increment = () => setCount(count + 1);
	const decrement = () => setCount(count - 1);

	useImperativeHandle(ref, () => ({
		reset: () => setCount(0)
	}));
}

export default forwardRef(Counter);

// parent.ts
const Component = () => {
	const counterRef = useRef<CounterRef>(null);

	const handleReset = () => counterRef.current?.reset();

	// Rendering code
	<Counter ref={counterRef} />
}
```

#### Explain useTransition

<iframe width="560" height="315" src="https://www.youtube.com/embed/1xjSQJWejZM?si=oz0H-kndnQJ2MYDO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useTransition hook is going to tell React that some updates in the UI are not priority updates and they could be interrupted by the updates which are higher priority. It works only with states.

```ts
const Component = () => {
	const [isPending, startTransition] = useTransition();
	const [tab, setTab] = useState<Tab>('about');

	const selectTab = (tab: Tab) => {
		startTransition(() => setTab(tab));
	}
}
```

#### Explain useDeferredValue

<iframe width="560" height="315" src="https://www.youtube.com/embed/yIpHTYo3PY0?si=7afeolb274ulISMU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The useDefferedValue hook takes in a value, and returns a new deferred value with the same properties just that the value lags behind and may not be updated to the latest value in every render.
Ideally, we use primitive values with useDeferredValue hook, if we want to use arrays or objects, we want to make sure that they are declared outside the scope of the component to not cause the infinite rendering.
It also takes an optional argument timeoutMs which is the delay in milliseconds before updating the deferred value.

```ts
const Component = () => {
	const [query, setQuery] = useState('');
	const deferredQuery = useDeferredValue(query, { timeoutMs: 500 });

	// Rendering code
}
```

#### Explain useLayoutEffect

<iframe width="560" height="315" src="https://www.youtube.com/embed/9GAt97z8Jc4?si=Ltkr3UMQ8wAzPhv2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

The signature of this hook is exactly the same as that of the useEffect hook, just that the code inside the useLayoutHook is executed synchronously unlike asynchronously in useEffect. 99% of the time, we don't require this hook and useEffect does the job, but the following code demonstrate one particular use case when useLayoutEffect could come in handy.

```ts
const userIds = [0, 1];

const Component = () => {
	const [userId, setUserId] = useState(userIds[0]);
	const [isAdmin, setIsAdmin] = useState(true);

	// Some piece of code which slows down rendering
	// Perhaps a complex calculation
	let now = performance.now();

	while (performance.now() - now < 500) {
		// do nothing
	}

	useEffect(() => {
		// Updating a state depending on some other state
		setIsAdmin(userId === userIds[0])
	}, [userId]);

	// Change the userId on button click
	const handleChange = () => {
		const otherId = userIds.find((id) => id !== userId);
		setUserId(otherId);
	}

	// Rendering code
	...
}
```

Here, when the button is pressed, the `handleChange()` function will update the `userId`, this will cause the component to re-render.
Then we face the render delay of $500$ milliseconds and then the code in useEffect will get triggered because `userId` has been changed.
The `setIsAdmin` state update will cause another re-render, and because this is asynchronous, the page gets rendered before finishing the update of `isAdmin` state.
This causes the component to render the `userId` and `isAdmin` status with a $500$ milliseconds lag.

If we change the useEffect hook to useLayoutEffect hook, the `setIsAdmin` state update happens synchronously and waits for the state to get update before rendering the page.
This causes the component to render the `userId` and `isAdmin` status at the same time but with a delay of $2*500=1000$ milliseconds, because the rendering happens after all the states gets updated.

The only point to keep in mind regarding useLayoutEffect hook is that it should be used only when we want the code inside the hook to run synchronously with respect to the rendering of the page, otherwise we use the useEffect hook.

### What is Context and how does it work? (dark mode example: changeable from any component and is global)

### What is state management and when is it useful? Library example

### What is recommended way to structure React code?

### What are some best practices of writing React code?

### What is React Dev Tools?

### What is a good way to test React Application?

### What are some Design Patterns in React?

1. Single Responsibility Principle: A component should focus only on one thing and then delegates everything else to other components.
2. Compound components: Components that are dependent on other components should be compounded together.
3. Create a custom hook for multiple useEffect.