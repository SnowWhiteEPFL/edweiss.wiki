### In this file, you will find documentation that might help you code and pass tests.

## General comments:

### To solve "`new NativeEventEmitter()` requires a non-null argument.", you need to mock the corresponding thing that you are trying to import.

You might want to mock Youssef's custom components, such as TView or TTouchableOpacity etc. Here are excerpts of those two components (the path should start from testing file):

### 🔴 TTouchableOpacity / TView / TText 🔴

```typescript

jest.mock('../../components/core/containers/TTouchableOpacity.tsx', () => {
	const { TouchableOpacity, View } = require('react-native');
	return (props: React.PropsWithChildren<TouchableOpacityProps>) => (
		<TouchableOpacity {...props}>
			<View>{props.children}</View>
		</TouchableOpacity>
	);
});

jest.mock('../../components/core/containers/TView.tsx', () => {
	const { View } = require('react-native');
	return (props: ViewProps) => <View {...props} />;
});

jest.mock('../../../components/core/TText.tsx', () => {
    const { Text } = require('react-native');
    return (props: TextProps) => <Text {...props} />;
});

```

As you can see, we are mocking the respective React-Native components.


Here other important mocks : 

### 🔴 Toast > show() / i18config / useRouter() / expo-router Stack and Screen 🔴

```typescript
jest.mock('react-native-toast-message', () => ({
    show: jest.fn(),
}));

jest.mock('@/config/i18config', () => ({
    __esModule: true, // This ensures it's treated as a module with a default export
    default: jest.fn((key: string) => key), // Mock `t` to return the key as the translation
}));

jest.mock('expo-router', () => ({
    useRouter: jest.fn(), // Mock useRouter
}));

// Mock expo-router Stack and Screen
jest.mock('expo-router', () => ({
    router: { push: jest.fn() },
    Stack: {
        Screen: jest.fn(({ options }) => (
            <>{options.title}</> // Simulate rendering the title for the test
        )),
    },
}));

```

## When testing components disconnected from Firebase:

It is important to isolate those components from other components that use Firebase. Do not put those two in the same file, otherwise this will lead to the compiler asking for Firebase mocking, even though it is unnecessary in this context. 

## Firebase : 

You might have encountered a "Invariant Violation: `new NativeEventEmitter()` requires a non-null argument." message. This means you have not mocked all the necessary firebase modules. Here are snippets that should help you.

```typescript

jest.mock('@react-native-firebase/auth', () => ({
	// Mock Firebase auth methods you use in your component
	signInWithCredential: jest.fn(() => Promise.resolve({ user: { uid: 'firebase-test-uid', email: 'firebase-test@example.com' } })),
	signOut: jest.fn(() => Promise.resolve()),
	currentUser: { uid: 'firebase-test-uid', email: 'firebase-test@example.com' },
}));

jest.mock('@react-native-firebase/firestore', () => {
	const mockCollection = jest.fn(() => ({
		doc: jest.fn(() => ({
			set: jest.fn(() => Promise.resolve()),
			get: jest.fn(() => Promise.resolve({ exists: true, data: () => ({ field: 'value' }) })),
		})),
	}));

	// Ensure firestore is mocked as both a function and an object with methods
	return {
		__esModule: true,
		default: jest.fn(() => ({
			collection: mockCollection,
		})),
		collection: mockCollection
	};
});

// Mock Firebase Functions
jest.mock('@react-native-firebase/functions', () => ({
	httpsCallable: jest.fn(() => () => Promise.resolve({ data: 'function response' })),
}));

// Mock Firebase Storage
jest.mock('@react-native-firebase/storage', () => ({
	ref: jest.fn(() => ({
		putFile: jest.fn(() => Promise.resolve({ state: 'success' })),
		getDownloadURL: jest.fn(() => Promise.resolve('https://example.com/file.png')),
	})),
}));
```
##Miscellaneous: 
```typescript

jest.mock('@/contexts/auth', () => ({
	useAuth: jest.fn(),					// mock authentication
}));

jest.mock('@/config/firebase', () => ({
    callFunction: jest.fn(),
}));

jest.mock('react-native/Libraries/Settings/Settings', () => ({
	get: jest.fn(),
	set: jest.fn(),
}));
jest.mock('@react-native-google-signin/google-signin', () => ({ // mock google sign-in
	GoogleSignin: {
		configure: jest.fn(),
		hasPlayServices: jest.fn(() => Promise.resolve(true)),
		signIn: jest.fn(() => Promise.resolve({ user: { id: 'test-id', email: 'test@example.com' } })),
		signOut: jest.fn(() => Promise.resolve()),
		isSignedIn: jest.fn(() => Promise.resolve(true)),
		getTokens: jest.fn(() => Promise.resolve({ idToken: 'test-id-token', accessToken: 'test-access-token' })),
	},
}));

jest.mock('@react-native-async-storage/async-storage', () => ({
	setItem: jest.fn(),
	getItem: jest.fn(),
	removeItem: jest.fn(),
}));

```
When using requestAnimationFrame(), add:
```typescript
jest.useFakeTimers(); // before the test description

await waitFor(() => {
        // inside, put the actions that depended on requestAnimationFrame(), i.e expect(someFunction).toHaveBeenCalled()
});
```

