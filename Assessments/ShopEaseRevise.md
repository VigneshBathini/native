# React Native – ShopEase Technical Revision Notes

## 1. Project Overview

**ShopEase** is an e-commerce application built using React Native and Expo.

### Main Features
- Product listing with API integration.
- Product search, category filtering and sorting.
- Product details with image carousel.
- Add to Cart and Favourites.
- Cart quantity management.
- Product pagination.
- Local persistence of cart and favourites.

### Technologies
- React Native
- Expo Router
- TypeScript
- Zustand
- TanStack React Query
- Axios
- AsyncStorage
- FlatList
- React Native Reanimated
- Jest

---

## 2. Navigation – Expo Router

Expo Router provides file-based navigation.

### Dynamic Routing

File:

`src/app/product/[id].tsx`

The `[id]` represents a dynamic route parameter.

**Navigate to Product Details:**

```tsx
router.push(`/product/${item.id}`);
```

**Get Product ID:**

```tsx
const { id } = useLocalSearchParams();
```

Example:

`/product/25` gives `id = 25`.

### Important Navigation Methods

| Method | Purpose |
|---|---|
| `router.push()` | Navigate to another screen |
| `router.back()` | Navigate to the previous screen |
| `router.replace()` | Replace the current screen in navigation history |

The Android hardware Back button is normally handled automatically by the navigation system.

---

## 3. FlatList and Performance

### What is FlatList?

FlatList is a React Native component used to display lists efficiently.

It uses virtualization, rendering visible and nearby items instead of mounting every item at once.

### FlatList vs ScrollView

| FlatList | ScrollView |
|---|---|
| Uses virtualization | Renders all children |
| Suitable for large lists | Suitable for small lists |
| More memory-efficient for large datasets | Can consume more memory |
| Supports pagination | Does not provide built-in list pagination |

### Important FlatList Props

| Prop | Purpose |
|---|---|
| `data` | List data |
| `renderItem` | Renders each item |
| `keyExtractor` | Provides a unique key |
| `initialNumToRender` | Initial number of items to render |
| `maxToRenderPerBatch` | Number of items rendered in each batch |
| `windowSize` | Controls the number of visible-area windows rendered |
| `getItemLayout` | Calculates item dimensions and offsets |
| `removeClippedSubviews` | Can detach off-screen views from the native view hierarchy |
| `onEndReached` | Detects when the user reaches the end of the list |
| `onRefresh` | Triggers pull-to-refresh |

### getItemLayout Example

Used when list items have fixed dimensions.

```tsx
getItemLayout={(data, index) => ({
  length: 120,
  offset: 120 * index,
  index,
})}
```

### Pull-to-Refresh

We use `onRefresh` and `refreshing` with FlatList.

```tsx
<FlatList
  data={products}
  renderItem={renderItem}
  refreshing={refreshing}
  onRefresh={fetchProducts}
/>
```

- `onRefresh` triggers the refresh function.
- `refreshing` controls the loading indicator.

---

## 4. Pagination – TanStack React Query

### What is useInfiniteQuery?

`useInfiniteQuery` manages paginated API requests and stores the pages of fetched data.

### Important Properties

| Property | Purpose |
|---|---|
| `queryKey` | Uniquely identifies a query |
| `queryFn` | Function that fetches API data |
| `getNextPageParam` | Determines the next page parameter |
| `fetchNextPage()` | Fetches the next page |
| `hasNextPage` | Indicates whether another page exists |
| `isFetchingNextPage` | Indicates whether the next page is loading |
| `isError` | Indicates an error |
| `refetch()` | Refetches the query |

### Pagination Flow

1. FlatList detects the end using `onEndReached`.
2. Calls `fetchNextPage()`.
3. React Query executes the API request.
4. API returns the next set of products.
5. New products are added to the existing pages.
6. FlatList displays the combined data.

### Example

If each page contains 10 products:

- Page 1: skip = 0
- Page 2: skip = 10
- Page 3: skip = 20
- Page 4: skip = 30

`hasNextPage` tells us whether another page is available.

---

## 5. API Integration – Axios

### What is Axios?

Axios is a promise-based HTTP client used to communicate with APIs.

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Fetch data |
| POST | Create data |
| PUT | Replace existing data |
| PATCH | Partially update data |
| DELETE | Delete data |

### Axios Instance

```tsx
const api = axios.create({
  baseURL: 'https://dummyjson.com',
  timeout: 10000,
});
```

### GET Request

```tsx
const fetchProducts = async () => {
  const response = await api.get('/products');
  return response.data;
};
```

### API Error Handling

```tsx
const fetchProducts = async () => {
  try {
    const response = await api.get('/products');
    return response.data;
  } catch (error) {
    console.log('Failed to fetch products:', error);
    throw error;
  }
};
```

`throw error` passes the error to React Query so it can update its error state.

### Request and Response Interceptors

- Request interceptor: Runs before the request. Useful for attaching authentication tokens.
- Response interceptor: Handles API responses and errors centrally.

### API Error UI

Use React Query's `isError` to show an error message and provide a retry option.

```tsx
if (isError) {
  return (
    <View>
      <Text>Failed to load products</Text>
      <Button title="Retry" onPress={() => refetch()} />
    </View>
  );
}
```

---

## 6. Search, Filter and Sort

### Search

Search finds products matching the user's search text.

### Filter

Filter selects products based on a condition, such as category.

```tsx
const filteredProducts = products.filter(
  (item) => item.category === 'beauty'
);
```

### Find

`find()` returns the first matching element.

```tsx
const product = products.find(
  (item) => item.id === 10
);
```

### Sort

Sort arranges products in a particular order.

**Low to High – Ascending**

```tsx
[...products].sort((a, b) => a.price - b.price);
```

**High to Low – Descending**

```tsx
[...products].sort((a, b) => b.price - a.price);
```

Important: `sort()` mutates the original array. Use a copy when sorting state or query data.

### Debouncing

Debouncing delays an operation until the user stops performing an action for a specified duration.

It helps avoid making API requests for every keystroke.

```tsx
useEffect(() => {
  const timer = setTimeout(() => {
    searchProducts(searchText);
  }, 500);

  return () => clearTimeout(timer);
}, [searchText]);
```

- `setTimeout()` schedules the search.
- `clearTimeout()` cancels the previous timer when the user types again.

---

## 7. Zustand – Global State Management

### What is Zustand?

Zustand is a lightweight state management library used to manage shared application state.

In ShopEase, it is useful for Cart and Favourites because multiple screens need access to the same data.

### useState vs Zustand

| useState | Zustand |
|---|---|
| Manages local component state | Manages shared/global state |
| State belongs to a component | State can be accessed across components |
| Useful for local UI changes | Useful for Cart and Favourites |

### Important Zustand Concepts

| Concept | Purpose |
|---|---|
| `create()` | Creates a store |
| `set()` | Updates state |
| `get()` | Reads current state inside store actions |
| Selector | Selects required state |
| `persist` | Persists store data |
| `getState()` | Accesses store state outside React components |

### Basic Store

```tsx
import { create } from 'zustand';

const useCounterStore = create((set) => ({
  count: 0,

  increment: () =>
    set((state) => ({
      count: state.count + 1,
    })),
}));
```

### Selector Example

```tsx
const count = useCounterStore(
  (state) => state.count
);
```

A selector subscribes to the selected state and helps avoid unnecessary updates from unrelated state changes.

---

## 8. Cart Management with Zustand

### Adding Products to Cart

When a product is added:

1. Check whether the product already exists using `find()`.
2. If it exists, increase its quantity.
3. Otherwise, add it as a new cart item.

```tsx
addToCart: (product) =>
  set((state) => {
    const existing = state.cart.find(
      (item) => item.id === product.id
    );

    if (existing) {
      return {
        cart: state.cart.map((item) =>
          item.id === product.id
            ? {
                ...item,
                quantity: item.quantity + 1,
              }
            : item
        ),
      };
    }

    return {
      cart: [
        ...state.cart,
        { ...product, quantity: 1 },
      ],
    };
  });
```

### Why Use map()?

`map()` iterates through an array and returns a new array.

We use it to update the matching product while preserving other products.

### Why Use find()?

`find()` checks whether a particular product already exists in the cart.

### Removing Products

Use `filter()` to create a new array without the selected product.

```tsx
removeFromCart: (productId) =>
  set((state) => ({
    cart: state.cart.filter(
      (item) => item.id !== productId
    ),
  }));
```

### Quantity Validation

We should prevent quantity from going below 1.

**UI validation:**

```tsx
<Pressable
  disabled={item.quantity <= 1}
  onPress={() => decreaseQuantity(item.id)}
>
  <Text>-</Text>
</Pressable>
```

**Store validation:**

Check `item.quantity > 1` before decrementing.

For stock validation, also prevent increasing quantity beyond the available stock.

Important: Validate in both the UI and the store.

### Cart Calculations

**Subtotal:**

```tsx
const subtotal = cart.reduce(
  (total, item) =>
    total + item.price * item.quantity,
  0
);
```

**Total Quantity:**

```tsx
const totalItems = cart.reduce(
  (total, item) => total + item.quantity,
  0
);
```

- `cart.length` = number of distinct product entries.
- `totalItems` = total quantity of all products.

---

## 9. Favourites and Persistence

### Favourites

Zustand can manage the favourites array globally.

When a user adds or removes a favourite, subscribed screens update automatically.

```tsx
const count = useFavouriteStore(
  (state) => state.favourites.length
);
```

### AsyncStorage

AsyncStorage is local, persistent, asynchronous key-value storage.

It can store non-sensitive data such as:

- Cart
- Favourites
- App preferences

### Zustand Persist Middleware

Persist middleware connects Zustand state with local storage.

```tsx
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

const useFavouriteStore = create(
  persist(
    (set) => ({
      favourites: [],

      addFavourite: (product) =>
        set((state) => ({
          favourites: [
            ...state.favourites,
            product,
          ],
        })),
    }),
    {
      name: 'favourites-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### How Persistence Works

1. User adds a product to favourites.
2. Zustand updates the state.
3. Persist middleware saves the state to AsyncStorage.
4. When the app restarts, Zustand restores the saved state through rehydration.

Important: Data is retained only if the persistence operation successfully completes before the app closes or crashes.

### AsyncStorage vs SecureStore

| AsyncStorage | Expo SecureStore |
|---|---|
| Non-sensitive data | Sensitive data |
| Cart and favourites | Authentication tokens |
| Not encrypted by default | Uses platform-provided secure storage |

Use Expo SecureStore for sensitive information such as authentication tokens.

---

## 10. Product Details

### Image Carousel

A horizontal FlatList can display multiple product images.

Important props:

- `horizontal`
- `pagingEnabled`
- `onViewableItemsChanged`

### Collapsible Description

Use local state to expand or collapse the description.

```tsx
const [expanded, setExpanded] = useState(false);
```

```tsx
<Text numberOfLines={expanded ? undefined : 3}>
  {product.description}
</Text>
```

### Loading UI

**ActivityIndicator:** Displays a loading spinner.

**Skeleton Loading:** Displays placeholder shapes that resemble the actual UI while content loads.

Skeletons are useful for initial screen loading; ActivityIndicator can be useful for smaller loading actions.

---

## 11. React Hooks and Performance

### useEffect

Runs after a component renders when its dependencies change.

Common uses:
- API calls
- Subscriptions
- Timers
- Side effects

### useFocusEffect

Runs when a navigation screen becomes focused.

Useful when we want to refresh data whenever a screen becomes active.

Example: Refresh cart data whenever the Cart screen is opened.

### useMemo

Memoizes a calculated value to avoid unnecessary recalculation.

Example: Cart total calculation.

```tsx
const total = useMemo(() => {
  return cart.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  );
}, [cart]);
```

### useCallback

Memoizes a function reference.

Useful when passing callbacks to memoized child components.

### React.memo

Prevents unnecessary child component re-renders when its props remain unchanged.

Example: ProductCard component.

### useRef

Stores a mutable value between renders without causing a re-render when `.current` changes.

Common uses:
- TextInput references
- Timers
- Preventing duplicate requests
- Previous values

### useEffect vs useLayoutEffect

| useEffect | useLayoutEffect |
|---|---|
| Runs after the UI is committed and generally after paint | Runs after commit before paint |
| API calls and subscriptions | Layout measurement and synchronous adjustments |
| Does not normally block painting | Can block painting |

---

## 12. React Native Animations

### Animated API

React Native's built-in animation API.

Useful for basic animations such as:
- Opacity
- Scale
- Movement

### React Native Reanimated

A library for smooth and complex animations.

Useful for:
- Gesture-based animations
- Complex transitions
- Smooth UI interactions

Reanimated can execute animation work on the UI thread through worklets.

---

## 13. Screen Lifecycle – AppState

React Native provides `AppState` to track the application's current state.

### Main States

| State | Meaning |
|---|---|
| `active` | App is in the foreground |
| `background` | App is running in the background |
| `inactive` | App is transitioning between states, mainly on iOS |

Example:

```tsx
import { AppState } from 'react-native';

useEffect(() => {
  const subscription = AppState.addEventListener(
    'change',
    (nextState) => {
      console.log(nextState);
    }
  );

  return () => subscription.remove();
}, []);
```

---

## 14. Error Boundaries

Error Boundaries catch JavaScript errors during rendering in their child component tree.

They display fallback UI instead of allowing the affected component tree to crash.

Important: Error Boundaries do not catch errors in:
- Event handlers
- API calls
- Asynchronous callbacks
- Their own error-handling logic

Use `try/catch` for API and asynchronous errors.

---

## 15. API Request Cancellation

### AbortController

AbortController cancels an ongoing Fetch API request.

```tsx
const controller = new AbortController();

fetch(url, {
  signal: controller.signal,
});

// Cancel request
controller.abort();
```

Useful when a user leaves a screen while a request is still running.

---

## 16. Lazy Loading and Code Splitting

### Lazy Loading

Loads data or components only when they are needed.

Example: Product pagination loads products in batches instead of loading everything at once.

### Code Splitting

Divides application code into smaller bundles so that users do not need to load all code upfront.

It can improve initial loading when supported by the bundling and loading setup.

---

## 17. Optimistic Updates

An optimistic update immediately updates the UI before waiting for the server response.

### Example: Add to Favourites

1. User taps the Favourite button.
2. UI updates immediately.
3. API request runs in the background.
4. If the API fails, roll back the UI or restore the previous state.

**Main benefit:** Faster perceived user experience.

---

## 18. Environment Variables and Security

Environment variables separate configuration from application code.

Examples:
- API base URL
- Environment-specific configuration
- Public configuration values

Important: Never store private API secrets or confidential credentials in a React Native app's environment variables. Mobile app bundles can be inspected.

Keep private secrets on the backend.

---

## 19. JavaScript Promises

### Promise.all()

Runs multiple promises and resolves only when all fulfill.

If one promise rejects, the combined promise rejects.

```js
Promise.all([api1(), api2(), api3()]);
```

### Promise.allSettled()

Waits for all promises to finish, whether they fulfill or reject.

Useful when we need successful API results even if another API fails.

```js
Promise.allSettled([api1(), api2(), api3()]);
```

### Promise Chain Error Handling

```js
Promise.reject(100)
  .catch((error) => {
    console.log(error);
    return 200;
  })
  .then((value) => console.log(value));

// Output:
// 100
// 200
```

After a `catch()` handles an error and returns a value, the next `.then()` executes successfully.

---

## 20. Expo EAS and Deployment

### Important Commands

| Command | Purpose |
|---|---|
| `eas build` | Builds the application |
| `eas submit` | Uploads the build to the app store |
| `eas update` | Publishes compatible OTA updates |

### Build Profiles

- Development: Used for development builds.
- Preview: Used for internal testing.
- Production: Used for production builds.

### Android Production Build

```bash
eas build --platform android --profile production
```

Android Play Store generally uses AAB.

iOS distribution uses IPA builds.

### OTA Updates

`eas update` publishes JavaScript and asset updates without requiring a new store build, provided the update is compatible with the installed native runtime.

Native code or native dependency changes generally require a new build.

### Deployment Flow

**Android:**

1. Generate AAB.
2. Upload to Google Play Console.
3. Test using internal or closed testing.
4. Submit for production release.
5. Roll out the application.

**iOS:**

1. Generate IPA.
2. Upload to App Store Connect.
3. Test through TestFlight.
4. Submit for App Review.
5. Release the application.

---

## 21. Firebase Crashlytics

Crashlytics is a Firebase tool used to monitor crashes in production applications.

It helps identify:
- App crashes
- Stack traces
- Device and OS information
- Crash frequency

Other crash-reporting tools include Sentry.

---

# Scenario-Based Questions and Answers

## 1. User taps Add to Cart multiple times

**Answer:**

I will handle this in the Zustand store. First, I check whether the product already exists using `find()`. If it exists, I increment its quantity using `map()`. Otherwise, I add it as a new cart item.

I will also validate the available stock.

Throttling can limit how frequently an action runs, but it is not a replacement for correct cart store logic.

## 2. User types quickly in Search

**Answer:**

I will use debouncing to delay the API request until the user stops typing for a specified duration. This avoids unnecessary API calls.

## 3. Product API fails

**Answer:**

I will use React Query's `isError` to identify the error, display a user-friendly error message, and provide a Retry button using `refetch()`.

## 4. Preserve Cart after app restart

**Answer:**

I will use Zustand persist middleware with AsyncStorage. Zustand manages the cart state, and persist middleware saves and restores the data locally.

## 5. Navigate to Product Details

**Answer:**

I will use Expo Router dynamic routing.

```tsx
router.push(`/product/${item.id}`);
```

Then retrieve the ID using `useLocalSearchParams()`.

## 6. Navigate back

**Answer:**

I can use `router.back()` to navigate to the previous screen. Android hardware Back is normally handled automatically.

## 7. Update Favourite count across screens

**Answer:**

I will use Zustand global state. When the favourites array changes, all components subscribed to the relevant selector update automatically.

## 8. Improve FlatList performance

**Answer:**

I will use FlatList virtualization and optimize it using `initialNumToRender`, `maxToRenderPerBatch`, `windowSize`, `getItemLayout`, and `keyExtractor`.

## 9. Prevent cart quantity going below 1

**Answer:**

I will add a condition in the UI to disable the minus button when quantity is 1. I will also validate the quantity inside the Zustand store before decrementing.

## 10. Preserve Favourites after restarting

**Answer:**

I will use Zustand persist middleware with AsyncStorage. The favourites state is saved locally and restored when the application starts again.

## 11. Sort products by price

**Answer:**

- Low to High: `a.price - b.price`
- High to Low: `b.price - a.price`

## 12. Refresh data whenever a screen opens

**Answer:**

I will use `useFocusEffect` because it runs when the screen comes into focus.

## 13. Store authentication tokens

**Answer:**

I will use Expo SecureStore because authentication tokens are sensitive information.

## 14. Refresh products using pull-to-refresh

**Answer:**

I will use FlatList's `onRefresh` and `refreshing` props.

## 15. One API fails, but other results are needed

**Answer:**

I will use `Promise.allSettled()` because it waits for all promises and provides the status of each result.

## 16. Calculate Cart Total

**Answer:**

I will use `useMemo` to memoize the calculated cart total and avoid unnecessary recalculations.

## 17. Prevent unnecessary ProductCard re-renders

**Answer:**

I will use `React.memo` so the child component does not re-render unnecessarily when its props remain unchanged.

## 18. Measure layout before painting

**Answer:**

I will use `useLayoutEffect` for layout measurements and synchronous adjustments before the screen paints.

## 19. Cancel an API request

**Answer:**

I will use `AbortController` and call `controller.abort()` to cancel an ongoing Fetch request.

## 20. Publish an OTA update

**Answer:**

I will use `eas update` to publish compatible JavaScript and asset updates without requiring a new app-store build.

---

# Important Quick Revision

| Concept | Remember |
|---|---|
| Global state | Zustand |
| Local state | useState |
| Local persistent storage | AsyncStorage |
| Secure storage | Expo SecureStore |
| API requests | Axios |
| API caching and pagination | TanStack React Query |
| Large lists | FlatList |
| Pagination trigger | onEndReached |
| Pull-to-refresh | onRefresh |
| Search optimization | Debouncing |
| Existing cart product | find() |
| Update cart item | map() |
| Remove cart item | filter() |
| Cart total | reduce() |
| Calculated value | useMemo |
| Memoized function | useCallback |
| Memoized component | React.memo |
| Previous screen | router.back() |
| Dynamic navigation | Expo Router |
| Screen focus | useFocusEffect |
| Layout measurement | useLayoutEffect |
| Cancel Fetch request | AbortController.abort() |
| Basic animations | Animated API |
| Complex animations | Reanimated |
| Multiple API results | Promise.allSettled() |
| OTA update | eas update |
| App build | eas build |
| App crash monitoring | Firebase Crashlytics |

---

# Topics to Practise Further

- Zustand store creation and actions without referring to notes.
- Cart quantity and stock validation.
- Zustand persist middleware implementation.
- React Query pagination implementation.
- Axios interceptors and API error handling.
- Expo Router dynamic navigation.
- FlatList optimization.
- JavaScript Promise output questions.
- React hooks differences.
- Explaining the complete ShopEase architecture and data flow.

**Preparation approach:** Understand the concept, write a small example, and practise explaining why you used it in ShopEase. Avoid memorizing definitions without understanding the implementation.